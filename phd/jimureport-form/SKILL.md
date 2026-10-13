---
name: jimureport-form
description: 把 Word/PDF/纸质表单做成积木报表（JimuReport）里可在线填报、提交入库的「填报表单」，或修改现有填报表单、配置字段绑定/填报数据源/跨表单选项引用。当用户提到做填报表、审批表、登记表、报告单要"能在线填写提交"、或问积木填报怎么配时使用。依赖 jimureport MCP。
---

# 积木填报表单生成（JimuReport 1.9.3）

把一份表单做成「可在线填报、提交即入库」的积木报表。全程走 jimureport MCP 工具，
只有两件事要出 MCP：建表 DDL（直连 MySQL）和删探针行（同）。

## 0. 开工前必问用户的三个问题（顺序问，别跳）

1. **存储表落哪个库？** 平台库 `jimureport`（数据源 `平台填报数据源`，id
   `tripform00000000000000000000000001`，复用现成、最省事）还是业务库 `wlrx`
   （数据源 `1262612382551961600`，数据要进业务系统时）？已有一张表就直接用（问清表名）。
   ——绝不自作主张选库。
2. **目标库里有同族表吗？** 有就 `list_table_fields` 拉出来**列名照抄**（迁移零成本），
   没有才新起英蛇命名（`project_name`），列注释写中文。
3. **枚举字段的选项从哪来？** 固定枚举（写死 static options）还是**来自其他表单已填的数据**
   （跨表单引用，见第 4 步）？后者要问清：源报表存哪张表、取哪个字段。

## 1. 源文档 → 字段清单

- `.doc`：`textutil -convert html -stdout x.doc`，把 HTML 的 table/tr/td 打平成行列+合并关系。
- `.pdf`：版式用 `pdftoppm -r 110 -png x.pdf /tmp/p` **看图**（文字流顺序不可靠）；文字直接抽。
- 产出一张字段表：中文名 / 英文列名 / 控件类型 / 必填 / 选项或来源 / 目标列类型。

## 2. 存储表

- 已有表：MCP `list_table_fields(db_source, table_name)` 核对列名与类型。
- 新建表：`run_sql` 不能执行 DDL（平台黑名单），必须直连：
  ```bash
  ssh lidongen@100.64.0.3 'docker exec -i jimureport-mysql mysql -uroot -proot \
    --default-character-set=utf8mb4 jimureport' < build_table.sql
  ```
  DDL 模板（**utf8mb4 必带**，否则中文注释写坏；含审计列）：
  ```sql
  CREATE TABLE IF NOT EXISTS <table> (
    id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    <业务列> VARCHAR(100) COMMENT '中文名',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP, created_by VARCHAR(50),
    updated_at DATETIME NULL, updated_by VARCHAR(50), del_flag TINYINT DEFAULT 0
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='<表中文名>';
  ```
- 业务库 wlrx 建表同样直连（确认能连上再承诺）。
- 建完用 `list_table_fields` 回读验证。

## 3. 控件选型（fillForm.componentFlag）

| 字段形态 | componentFlag | 要点 |
|---|---|---|
| 单行文本 | `input-text` | 基础模板，其他都从它改 |
| 多行文本 | `input-textarea` | 同上换 flag |
| 数字 | `InputNumber` | `precision/isLimitMinNum/minNum/isLimitMaxNum/maxNum` |
| 日期 | `DatePicker-date` | `dateFormat:"yyyy-MM-dd"`, `dateShowType:"date"` |
| 枚举单选 | `JRadio` | `dataSource:"static"` + `options:[{label,value}]`；**tinyint 列 value 用数字** |
| 枚举下拉 | `JSelect` | 同 JRadio，多 `multiple:""` |
| 金额 | `JMoney` / 人员 `JUser` / 部门 `JDepartment` | 平台已有，需要时参考报表 994504692756684800 |

## 4. 跨表单选项引用（一个表单的字段选项 = 另一个表单已填的数据）

机制：**生成时快照**——用 `run_sql` 从源表拉去重值，注入成 static options。

```text
多数据源时逐库拉再合并：run_sql(db_source=A, sql="SELECT DISTINCT x FROM t1 WHERE del_flag=0")
                       + run_sql(db_source=B, sql="SELECT DISTINCT x FROM t2")
                       → 合并去重 → options=[{label: v, value: v} 或数字 value]
```

- 选项值类型对齐目标列（tinyint 列 value 用数字）。
- 明确告知用户：这是**快照**，源表新增值后要刷新就重跑生成（update_report 整体替换）。
  实时联动需要 API 数据集 + HTTP 端点，本平台没有现成端点，**不要承诺实时**。
- 字典（`list_dict`/`list_dict_items`）只适合平台级静态枚举，不适合本场景。

## 5. 设计 JSON（Luckysheet 子集）铁律

1. **`cell.style` 必须是顶层 `styles` 数组的整数下标**。写成样式对象 → 填报页渲染器
   `TypeError: Cannot convert undefined or null to object` → 控件在、文字全丢（最大坑）。
2. **合并单元格双登记**：cell 里 `"merge":[行跨-1, 列跨-1]`（相对值）+ 顶层 `merges:["B5:F5"]`。
3. **`dbFieldBind.dbTable` 必须是 `"<数据源id>,<表名>"` 整串**，只写表名提交成功但不落库。
4. 标签格就是普通文本格，别写 label/requiredRelevanceCell（设计器会清掉）。
5. 多行文案用「多行格子+行高」，别在 text 里塞 `\n`。
6. 填报表单的顶层必备键：`"submitForm":1` + `submitHandlers`（见第 6 节）。

顶层骨架（照抄后只改业务部分）：

```jsonc
{
  "loopBlockList": [], "area": false,
  "printConfig": {"layout":"portrait","paper":"A4","width":210,"height":297,"definition":1,"isBackend":false,"marginX":10,"marginY":10},
  "zonedEditionList": [], "hiddenCells": [], "pyGroupEngine": false,
  "hidden": {"rows": [], "cols": []},
  "querySetting": {"izDefaultQuery": true, "izOpenQueryBar": false},
  "queryFormSetting": {"useQueryForm": false, "dbKey": "", "idField": ""},
  "recordSubTableOrCollection": {"group": [], "record": [], "range": []},
  "dbexps": [], "dicts": [], "freeze": "A1", "autofilter": {}, "validations": [],
  "dataRectWidth": 660,
  "cols": {"0": {"width":170}, "1": {"width":160}, "2": {"width":170}, "3": {"width":160}, "len": 100},
  "rows": {"0": {"cells": {"0": {"text":"标题","style":3}}, "height":32}, "len": 100},
  "merges": [], "styles": [],
  "rpbar": {"show": true, "pageSize": "", "btnList": []},
  "fixedPrintHeadRows": [], "fixedPrintTailRows": [], "displayConfig": {},
  "fillFormInfo": {"layout": {"direction": "horizontal", "width": 200, "height": 45}},
  "background": false, "name": "sheet1", "freezeLineColor": "rgb(185, 185, 185)",
  "submitForm": 1,
  "submitHandlers": [ /* 见第 6 节 */ ]
}
```

控件格示例（单行文本，其他类型照第 3 节改 flag/参数）：

```jsonc
"1": {"text": " ", "style": 0, "fillForm": {
  "componentFlag": "input-text", "component": "Input", "field": "project_name",
  "value": "", "defaultValue": "", "placeholder": "", "required": false,
  "requiredTip": "不能为空~", "pattern": "", "patternErrorTip": "",
  "dbFieldBind": [{"dbTable": "<数据源id>,<表名>", "dbField": "project_name"}]}}
```

## 6. 提交契约（决定能不能落库）

`submitHandlers` 模板（放进设计 JSON 顶层）：

```jsonc
[{"type":"sql","code":"<任意短码>","name":"<表中文名>","isMain":true,"isEdit":false,
  "dbSource":"<数据源id>","dbTable":"<表名>","idField":"id","idStrategy":"ATOMIC","fkField":""}]
```

创建/更新必须走 MCP 的 `submit_form` 参数（它把 `submitForm:1` 写进 designerObj，
服务端只有从那里才会更新 `jimu_report.submit_form` 列；只写在 json_str 里该列不会变）：

```text
create_report(name, json_str=设计JSON, category_id="1011126161407836160", submit_form=true)
```

数据集（create_dataset）**不是**填报必须的——落库靠 submitHandlers + dbFieldBind，不靠 dataList。

## 7. 验证闭环（缺一不可）

1. **渲染**：浏览器打开 `get_report` 返回的 `view_url`，等 6–7s；断言 `pageerrors == 0`
   （有 jmsheet.js TypeError = 设计 JSON 结构问题，回第 5 节铁律排查）；
   **截图人眼确认**（`document.body.innerText` 不可信，canvas 渲染查不到文字）。
2. **提交**：MCP `submit_form_data(report_id, fields={...})` 发一条探针
   （字段名=dbField；单选传 value、tinyint 传数字、日期 "yyyy-MM-dd"）→ 返回新行主键。
3. **回读**：`run_sql(db_source, "SELECT ... WHERE <探针标识列>='<探针值>'")` 确认落库。
4. **清理**：`run_sql` 不能 DELETE——直连删探针行：
   ```bash
   ssh lidongen@100.64.0.3 "docker exec jimureport-mysql mysql -uroot -proot jimureport \
     -e \"DELETE FROM <表> WHERE id='<探针行id>';\""
   ```
5. 探针报表用 `delete_report` + `purge_report` 清干净。

## 8. 报错对照（遇到直接查这里）

| 现象 | 根因 | 处置 |
|---|---|---|
| 填报页只有控件，文字/边框全丢，控制台 TypeError | cell.style 写成了对象 | 改成 styles 数组整数下标 |
| 提交报「数据提交失败，请重试~」 | 绑定的字段不是目标表的列（列名拼错/表选错） | `list_table_fields` 核对后改 dbField |
| 提交 success 但 `result: []` 且库里没行 | 提交的字段不在该表单的 fillForm 绑定里，被服务端丢弃 | fields 里只放已绑定字段，用 get_report 核对 |
| 提交报「请先配置【填报数据源】」 | submitHandlers 空/缺 dbSource | 按第 6 节补 handler |
| 提交成功但库里没有（result:[]） | dbFieldBind.dbTable 只写了表名 | 改成 `"<数据源id>,<表名>"` |
| 提交报参数有误 | tinyint 列传了字符串 | 选项 value 用数字 |
| 提交后列表页还是「普通报表」 | submit_form 列没置 1 | create/update 时传 `submit_form=true` |
| run_sql 报「可能存在SQL注入风险」 | 平台过滤（information_schema/字面量） | 元数据改用 list_table_fields / list_tables |
| describe_sql 报「数据为空无法解析」 | 空结果集推不出类型 | 换有数据的表，或用 list_table_fields |
| 改完设计页面没变化 | 会话过期/缓存 | 重新登录，浏览器 reload |
| 中文列注释变 ???? | mysql 字符集 | 加 `--default-character-set=utf8mb4` |

## 9. 交付清单

报表 id + view_url、存储表名、字段映射表（中文↔列名↔控件）、
跨表单选项的来源与快照时间、探针已清理的证明（reports total / 回收站计数）。
