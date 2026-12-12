---
trigger: model_decision
description: "桌面技术选型、MyGO 原生 UI、WebView 混用、Wails/Tauri 备选方案、原生模块或桌面端打包与验收时适用。"
---

# 桌面应用与 MyGO

## 选型

- 本地工具、跨平台客户端、重视启动速度和内存占用的应用优先评估 MyGO 原生 UI（`github.com/egoist/mygo/ui`）。不为采用 MyGO 改造已有纯 Web 或其他语言项目。
- 编码前核对目标版本的控件覆盖、目标平台打包与签名、更新方式、预发布版本风险及近期破坏性变更。只把项目确实需要的能力作为选型门槛。
- 关键需求不满足时说明缺口。优先评估 Wails + Web 前端，需要 Rust 生态或特定打包能力时评估 Tauri。全新项目可按既定备选方案推进并记录理由，既有项目重大迁移需有明确授权。
- 按窗口或页面选择渲染方案。低开销、原生交互优先原生 UI。复杂网页交互、已有 Web 代码或浏览器生态依赖可用系统 WebView。混用前核实该版本及目标平台的能力，在 README 或决策记录说明原因。

## 环境和依赖

- MyGO 新项目采用 Go 1.27.3+ 作为默认基准。核对所选发布标签的 `go.mod`、应用声明和实际工具链，遵守更高要求。已有项目按其锁定版本核实，无需仅为追随主分支而升级。
- 纯原生项目不额外引入 Web 工具链。使用 Web 前端时核对 Bun、系统 WebView 和各平台运行时。允许 MyGO、Wails、Tauri 的内嵌前端沿用官方构建模板，包括 Vite。独立网站遵循 [前端规范](frontend.md)。
- 先核对官方控件、插件与示例，确认目标版本提供所需 API 再使用。检查布局和导航（Column、Row、Grid、分栏、侧栏、标签页、路由）、编辑（命令面板、代码、差异、Markdown、富文本）、数据展示（虚拟列表、表格、树、图表）及主题、弹簧动画、过渡效果。
- 数据库、网络、文件监视等能力优先评估官方插件。复用 Rust 等原生模块时先核对稳定性、平台和打包限制。只给 WebView 暴露必要能力，校验跨边界调用，参阅 [安全规范](security.md)。

## 验收与资料

- 按 [界面规范](ui-design.md) 检查缩放、窗口尺寸、键鼠、主题和焦点。测试启动、关闭、重开、后台任务退出及关键错误路径。交付安装包时验证目标系统的打包、资源、运行时与项目要求的签名或更新流程，未经授权不发布。
- 按需查阅官方 [总览](https://mygo.run/zh/docs)、[快速开始](https://mygo.run/zh/docs/getting-started)、[原生 UI](https://mygo.run/zh/docs/ui)、[Web 前端](https://mygo.run/zh/docs/frontend)、[插件](https://mygo.run/zh/docs/plugins) 和 [原生模块](https://mygo.run/zh/docs/native-modules)。在线资料与选定版本不一致时核对对应标签源码。
