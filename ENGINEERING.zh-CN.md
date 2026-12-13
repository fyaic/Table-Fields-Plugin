# Table Fields — 工程文档

> 如何在**不脱离纯 Markdown** 的前提下，为一张普通 pipe 表格叠加"有类型、可交互"的列。
> 单文件插件（`main.js`），纯 JS，免构建。

[English](ENGINEERING.md) · **中文** — [‹ 用户 README](README.zh-CN.md)

## 架构

```mermaid
flowchart TD
    MD["📄 Markdown 笔记<br/>(唯一真源)<br/>pipe 表格 + &lt;!-- table-fields --&gt; 配置注释"]

    MD --> PARSE["解析层<br/>findSmartTables · parseConfigBlock<br/>getCellRanges"]

    PARSE --> RV["阅读视图<br/>registerMarkdownPostProcessor<br/>→ enhanceTables()"]
    PARSE --> LP["实时预览<br/>requireApiVersion(1.5.0)"]
    PARSE --> SM["源码模式<br/>editorLivePreviewField 守卫<br/>→ 不处理，保持原始 Markdown"]

    RV --> CELLS["可交互 / 格式化单元格<br/>checkbox · select · date · currency · percentage"]
    LP --> LEGACY["Obsidian &lt; 1.5<br/>SmartTableWidget"]
    LEGACY --> CELLS
    LP --> NATIVE["Obsidian 原生表格编辑器<br/>NativeTableFields"]
    NATIVE --> CELLS
    NATIVE --> MENU["表头菜单<br/>editor-menu → showColumnMenu()"]

    CELLS -->|"勾选 / 选择"| WB["回写<br/>editor.setLine · vault.process · view.dispatch"]
    MENU -->|"设类型"| WCFG["重写配置注释<br/>serializeConfig()"]

    WB --> MD
    WCFG --> MD
```

Markdown 笔记是**唯一真源**。没有任何东西存在笔记之外——配置就在每张表上方的 HTML 注释里，每次编辑都
直接写回 pipe 表格。实时预览和阅读视图共用同一套列定义。

## 各功能如何实现

### 配置 = 相邻的 HTML 注释
每张智能表由紧贴其上方的 `<!-- table-fields id="…" v="1" cols: … -->` 注释声明。`findSmartTables()`
扫全文找这些注释，把每个注释和它下方的表格配对（跳过空行），记录注释行区间、表头行、最后一行数据。
`parseConfigBlock()` 把注释体解析成 `{ id, version, cols[] }`。**没有**注释的表格永不被接管。

### 阅读视图 —— markdown 后处理器
`registerMarkdownPostProcessor` 按渲染块触发。`enhanceTables()` 用 `ctx.getSectionInfo(el)` 取回
表格的**源码行区间**，匹配配置，再用 `enhanceCell` 增强相应单元格，跳过实时预览中的原生表格。

### 实时预览 —— 保留原生表格编辑器
在 Obsidian 1.5 及以上版本中，插件注册原生表格扩展。旧版本保留原来的
`smartTableField` 和 `SmartTableWidget`。两种路径共用字段渲染和列类型菜单。

`nativeTableField` 按表头行号索引列定义。块级装饰仅隐藏配置注释，选中注释后即可查看源码。
源码模式下不添加装饰或控件。

`NativeTableFields` 在 Obsidian 的 `.cm-table-widget` 中为非编辑状态的单元格添加控件。
焦点、选区、文字输入和表格命令仍由原生编辑器处理。视图插件在文档或可视区域变化后刷新控件，
并监听表格的异步重绘。没有匹配的原生表格时，编辑器保持原样。

### 回写
控件值改变时，`tableAt` 定位当前表头，`rowCells` 根据当前行索引和 `getCellRanges` 找到源码区间。
确认列类型和原值匹配后才提交修改。阅读视图使用当前编辑器的 `setLine`，必要时使用 `vault.process`。
空白复选框仅在勾选时写入。

### 列类型
移动列后，`columnsFor` 按表头名称匹配类型，建议各列使用不同名称。改名时，如果列数不变且旧名称
已不存在，可按位置匹配。调整表格结构时不改写配置注释。右键单击已配置的表头时，插件通过
`editor-menu` 添加 **Table Fields: Column type** 菜单项。选定类型后，`serializeConfig` 按当前列顺序重写注释。

### "标记表格"命令
`markTableAsSmart()` 找到光标周围的表格，从一行样本数据推断每列类型（`inferType`：checkbox / date /
percentage / currency / text），插入一段现成的配置注释。

## 关键模块（全在 `main.js`）

| 符号 | 职责 |
| --- | --- |
| `parseConfigBlock` / `serializeConfig` | 解析 ⇄ 序列化 `<!-- table-fields … -->` 注释 |
| `findConfigForTable` / `findSmartTables` | 为表格定位配置（阅读视图 / 全文扫描） |
| `getCellRanges` | 每个单元格的字符偏移（竖线之间）——回写的基础 |
| `enhanceTables` / `enhanceCell` | 阅读视图渲染 + 控件 |
| `nativeTableField` / `tableState` | 索引表头并折叠配置注释 |
| `NativeTableFields` / `enhanceLiveCell` | 为实时预览中的原生表格添加控件 |
| `tableAt` / `rowCells` | 定位当前表格和行对应的源码区间 |
| `MarkdownSmartTablesPlugin` | `onload`：注册后处理器、编辑器扩展、命令 |

## 如何扩展

添加列类型时，更新 `enhanceCell`、`fieldDisplay`、`renderLiveField` 和 `showColumnMenu`。如需自动识别，再更新
`inferType`。行列操作由 Obsidian 原生编辑器处理。

## 开发与构建

- **免打包。** `require("obsidian")` 和 `require("@codemirror/*")` 在运行时解析到 Obsidian 自带的
  副本——千万别自己打包 CM6，否则类不匹配、扩展失效。
- 发布 `main.js`、`manifest.json`、`styles.css`、`versions.json`。
- 语法检查：`node --check main.js`。

## 测试

纯逻辑（配置解析、pipe 单元格区间替换、加载/接线）用一套离线 Node 测试验证——stub 掉 `obsidian` 模块，
不需要 Obsidian 图形界面。CM6 实时预览路径和后处理器路径在 Obsidian 里对着示例笔记手动验证。

在桌面端和移动端的实时预览中编辑文本单元格，运行 **Table: Add row below**，编辑新行、勾选复选框并选择下拉选项。
移动该行后再次切换复选框，确认只有目标单元格发生变化。移动列、调整对齐方式，检查表头菜单中是否同时包含
**Table** 和 **Table Fields: Column type**。在源码模式核对 Markdown，再切换到阅读视图和实时预览检查控件。
在测试表格旁放一张未配置的普通表格，确认其保持原样。

在 1.5 之前的版本中，确认只显示一个旧版表格组件，复选框、下拉列表和表头菜单都能正常使用。
