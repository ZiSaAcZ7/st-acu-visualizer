# 数据库可视化前端（个人精简分支）

基于上游 [shuiyue-cmyk/st-acu-visualizer](https://github.com/shuiyue-cmyk/st-acu-visualizer) `V17.7.7` 衍生的个人精简分支（`personal` 分支，`V18.0.0`），面向原版 **SillyTavern** 与 **AlbusKen/shujuku `2.2.2`**。

## 主要改动

- **精简冗余模块**：彻底移除「选项面板（行动选项）」「正文替换（被替换正文框）」及上游停维公告/外链。
- **保留基础功能**：数据库表格浏览、分页、搜索、倒序、隐藏、排序、速览、高亮、默认关闭的手动编辑开关、仪表盘、底部快捷按钮（工作台 / 表格编辑器 / 一键追平 / 设置 / 收起）、跨聊天串表保护。
- **内置个人主题**：内置「液态玻璃·暗红 (`liquidglass`)」主题（含前端面板与 `#acu-app-v2` 工作台样式），并设为默认。
- **设置跟随酒馆本体**：7 项核心设置统一存入 `extension_settings.acu_visualizer_personal`（首次加载自动从浏览器 `localStorage` 平滑迁移并剔除废弃键，之后跨设备自动同步）；仅临时快照、面板高度、折叠态与当前 Tab 保留在本地。
- **兼容性修复**：适配 `AlbusKen/shujuku 2.2.2` 一键追平与高级模式按钮文案，修复 `toastr` 参数顺序。
- **代码来源声明**：仅基于 `shuiyue-cmyk/st-acu-visualizer` 改造，不包含任何其他第三方 fork 的代码资产。

## 校验

```bash
node --check index.js
node ../scripts/verify_fork.js
```
