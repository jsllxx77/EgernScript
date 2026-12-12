---
trigger: model_decision
description: "新建或开发 Web 网站、SaaS 后台、桌面内嵌 Web 前端、TypeScript、Next.js、shadcn/ui、状态与动画库选型及前端构建时适用。"
---

# Web 前端工程

## 项目边界

- 新建独立网站、SaaS 后台、纯 SPA 和浏览器内部工具统一采用 Next.js App Router + React，不使用 Vite 初始化。已有 Vue 或其他框架保持原有方案。桌面内嵌 WebView 可沿用框架模板，详见 [桌面开发](mygo.md)。
- 新项目默认 TypeScript 严格模式、Tailwind CSS v4 和兼容的 Node.js LTS。在 README 记录初始化时的 Node.js、Next.js、React、Tailwind 及包管理器版本。沿用已有项目包管理器和锁文件，检查脚本后再运行。
- 组件优先复用已有实现。新项目默认 shadcn/ui + Base UI，组件源码纳入项目。已有 Radix UI 保持一致，缺少必要组件或维护有困难时再评估迁移。图标统一使用 Lucide React 或 Phosphor Icons。

## 组件与数据

- 页面组织布局和流程，组件承担明确的交互或展示职责，按复杂度分离数据访问和业务逻辑。明确外部数据类型与运行时边界，避免无依据的 `any`、类型断言或屏蔽类型错误。
- 明确服务端与客户端组件边界，将浏览器 API、状态和事件处理限制在需要的位置。服务端凭据不进入客户端包、页面载荷或公开配置。涉及鉴权和请求时参阅 [安全规范](security.md)。
- 优先使用框架已有的数据能力。需要服务端状态缓存与同步时选 TanStack Query，纯客户端共享状态按需选 Zustand。避免双份状态、无意义的 Effect、重复请求和渲染。明确提交中、失败、重试和缓存失效路径。

## 按需选用的界面能力

- 动画优先 Motion（包名 `motion`，从 `motion/react` 导入）。新复制的组件先检查 API 兼容性，避免同时引入 `framer-motion`。简单排序可用 Reorder，分栏用 `react-resizable-panels`，复杂跨容器拖拽用 `@atlaskit/pragmatic-drag-and-drop`，已有 `dnd-kit` 项目继续沿用。
- 图表优先 shadcn/ui Charts（Recharts）。大数据量或特殊绘制需求先测量再决定是否改用其他库，记录理由。
- Magic UI、Aceternity UI 限官网、落地页和营销页，按需复制单组件源码。后台默认不用。粒子效果优先轻量 Canvas，确需三维效果再用 Three.js 或 WebGL，检查首屏和帧率。
- 按 [界面规范](ui-design.md) 验收视觉和交互。运行项目定义的类型检查、Lint、测试和适用的生产构建，范围见 [调试和验证](testing.md)。检查浏览器控制台、请求失败与关键页面的实际渲染。
