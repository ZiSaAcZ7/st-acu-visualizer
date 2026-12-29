# 数据库可视化前端（ST 精简版）

> [!IMPORTANT]
> **这不是一个应当被正常升级的版本，仅仅是一个个人自用的精简分支。**
> - 本分支**不会有任何后续的功能更新**，仅可能会对作者的自用环境进行版本适配方面的更新。
> - **不推荐原版插件的使用者切换到本分支**（会少功能），除非你和作者的需求恰好完全一致而简单。
> - 如需完整功能或持续维护，请继续使用原版 [`shuiyue-cmyk/st-acu-visualizer`](https://github.com/shuiyue-cmyk/st-acu-visualizer) 或社区主流维护分支。

基于上游 [shuiyue-cmyk/st-acu-visualizer](https://github.com/shuiyue-cmyk/st-acu-visualizer)（`V17.7.7`，纯 MIT 提交 `bf7cee0`）Fork 的个人精简维护版，面向原版 **SillyTavern** 与数据库扩展 [AlbusKen/shujuku](https://github.com/AlbusKen/shujuku)（当前已适配 **`2.2.2`**）。

定位很简单：**去掉非核心功能，只保留最稳妥的数据库表格可视化与基础编辑，让前端设置随酒馆本体跨设备同步，并自带低雾无色「液态玻璃·暗红」主题。**

## 安装

1. 打开 SillyTavern
2. 进入 `Extensions`（扩展）
3. 点击 **「Install extension from Git URL」**
4. 粘贴本仓库地址：
   ```text
   https://github.com/ZiSaAcZ7/st-acu-visualizer
   ```
5. 安装完成后刷新页面（`Ctrl + F5`）

> 本仓库 `manifest.json` 已默认设置 `"auto_update": false`，避免意外覆盖。

## 环境要求

- SillyTavern `1.12.13+`（已在 `1.20.1` 实机部署使用）
- 已安装并启用数据库扩展 [`AlbusKen/shujuku`](https://github.com/AlbusKen/shujuku)（本扩展依赖其 `AutoCardUpdaterAPI` / `AutoCardUpdaterV2API` 接口）

## 相比上游 `V17.7.7` 的核心变化

### 1. 精简非核心模块
- **已彻底移除**：
  - 「行动选项」面板（含选项表拆分、发送抑制与选项样式）
  - 「被替换的正文」内嵌框（含 `MESSAGE_UPDATED` 订阅与相关设置）
  - 原仓库的 ST 停维公告弹窗与外链按钮
- **保留的基础核心功能**：
  - 全部数据库表格分页浏览、搜索、倒序、隐藏、排序、视图切换（单列 / 双列）、卡片速览与新增内容高亮
  - 手动编辑表格总开关（**默认关闭**，关闭时仅可查看；在「全能设置 → 表格管理 → 允许手动编辑表格」开启）
  - 自定义仪表盘（卡槽绑定表格，支持导航悬浮窗与最新消息内嵌）
  - 底部快捷按钮：打开数据库工作台、打开表格编辑器、一键追平、全能设置、收起 / 展开
  - 跨聊天串表保护（`CHAT_CHANGED` 自动清理缓存与待删状态）

### 2. 前端设置跟随酒馆本体保存（跨设备自动同步）
- 7 项核心设置（`uiConfig`、`tableOrder`、`actionOrder`、`reverseTables`、`hiddenTables`、`tableStyles`、`dashConfig`）统一存储于酒馆服务端 `extension_settings.acu_visualizer_personal`，通过 `saveSettingsDebounced()` 自动随酒馆 `settings.json` 持久化，**在手机 / 平板 / 电脑上打开同一个酒馆即可自动同步**。
- **首次加载自动迁移**：检测到浏览器 `localStorage` 中存在旧配置时自动平滑迁入酒馆本体，并自动剥离已废弃的选项 / 正文替换相关配置键。
- 若宿主未提供 `extensionSettings` 接口，自动回退读写 `localStorage`。
- 仅本机/临时状态保留在浏览器 `localStorage`（避免膨胀 `settings.json`）：
  - `acu_data_snapshot_v18_5`（临时 diff 基线快照）
  - `acu_table_heights`（按设备屏幕高度独立记忆）
  - `acu_ui_collapse_state`（当前折叠态）
  - `acu_active_tab`（当前打开标签页）
  - `acu_dash_collapse_state`（嵌入式仪表盘折叠态）

### 3. 内置「液态玻璃·暗红 (`liquidglass`)」主题（默认）
- 同时覆盖 **前端可视化面板**（底部栏、展开表格面板、卡片/条目、按钮、弹窗、嵌入式仪表盘）与 **数据库 `#acu-app-v2` 工作台**。
- 视觉特征：无色清澈零重度毛玻璃雾化 + 4% 低饱和暗红（`#df8394`）点睛 + `superellipse(1.68)` 连续曲率与桌面低 DPR 抗锯齿优化。
- 仍完整保留原有主题切换下拉框，可随时切回其他主题。

### 4. 适配 `AlbusKen/shujuku 2.2.2` 与独立基础 Bug 修复（`V18.1.0`）
- **批量删除安全加固**：增加防重入锁与按钮转圈加载态（`fa-spinner`），开始删除时冻结行身份快照（`frozenRowIds`），每删一行前实时校验当前聊天 ID（中途切聊天立即中止并提示剩余行数），删除后同步更新高亮基线。
- **编辑、弹窗与空表体验**：整行编辑保存失败（如数据库正忙）时保留弹窗与输入内容方便重试；新增 `bindBackdropClose` 遮罩防拖选误关（覆盖设置、整行编辑、单元格编辑、卡槽设置与速览共 5 处弹窗）；开启手动编辑时，空表提供「新增一行」按钮（共用 `insertBlankRow`）；卡片、速览与整行编辑按表头长度自动补齐老行缺失的新增列。
- **排序、搜索、分页与高亮**：跨不同角色卡排序时保留隐藏表及其他卡的已有表顺序；排序期间到达的数据库更新在退出排序后自动补刷新；搜索跳过隐藏的 `row_id` 列并同步更新页码栏与多选绑定；删除末页唯一一行后停留在新的最后一页；关闭「新增内容高亮」时不再把变化行置顶（`searchCacheKey` 同步区分）；新行标题正确应用高亮样式；外部自动填表更新时自动推进高亮基线；全部 `.data('table')` 统一改为 `.attr('data-table')` 修复纯数字表名；隐藏当前表或关闭仪表盘时自动收起面板。
- **仪表盘、追平与兼容性**：仪表盘卡槽精确匹配优先、包含匹配兜底；嵌入式仪表盘记忆展开/收起状态（存储满时内存态仍生效）；一键追平适配 `shujuku 2.2.2` 的「一键追平还没填的内容」「一键追平」「切换到高级模式」文案，检测按钮忙态且无变化时不误报完成；「点面板外自动收起」改用原生 `document.addEventListener`，避免与部分悬浮窗扩展编辑保护冲突；修复 7 处两参 `toastr.xxx(msg, { timeOut })` 传参顺序 Bug。

## 版本与数据库适配

| 前端版本 | 适配 ST 数据库 | 说明 |
| :--- | :--- | :--- |
| **V18.1.0**（当前） | `AlbusKen/shujuku 2.2.2` | 独立补齐四大类基础功能 Bug 修复 |
| V18.0.0 | `AlbusKen/shujuku 2.2.2` | 从 `shuiyue-cmyk V17.7.7` 精简 Fork，移除选项/正文替换、内置液态玻璃主题、设置随酒馆保存 |
| V17.7.7（上游基线） | 9.2.5 / 1.0.0（更名） | 上游 `shuiyue-cmyk/st-acu-visualizer` 基线版本 |

详细变更记录见 [CHANGELOG.md](CHANGELOG.md)。

## 维护与致谢

- 原作者：夏休期
- 二改：a1185673398
- 三改：星火
- 四改（上游基线）：Crino（[shuiyue-cmyk/st-acu-visualizer](https://github.com/shuiyue-cmyk/st-acu-visualizer)）
- 精简 Fork 维护：ZiSaAcZ7

## 许可证

本仓库基于上游 `shuiyue-cmyk/st-acu-visualizer` `V17.7.7`（纯 MIT 提交 `bf7cee0`）衍生，继续采用最宽松的标准 [MIT License](LICENSE)。
