# 开放 UI 资源与低成本采用指南 v0.1

日期：2026-11-29。状态：CANDIDATE / 文档研究；未安装、未构建、未进行模拟或产品验收。此文档仅索引公开资料，不复制第三方代码、素材或付费组件，不授予额外许可。

## 资源索引

| 方向 | 官方入口 / 上游 | 预期适用 | 授权初筛（采用时须核对固定版本） |
|---|---|---|---|
| 基础组件 | [shadcn/ui](https://ui.shadcn.com/) / [源码](https://github.com/shadcn-ui/ui) | React 组件、tokens、表单 | MIT |
| 管理后台 | [Shadcn Admin](https://github.com/satnaing/shadcn-admin) | Vite/React 管理后台参考 | MIT 候选 |
| 管理后台 | [TailAdmin Free](https://github.com/TailAdmin/free-react-tailwind-admin-dashboard) | 后台布局、统计、表格 | MIT 候选，仅免费仓库 |
| 页面模板 | [Bundui shadcn UI kit](https://github.com/bundui/shadcn-ui-kit) | 页面及表单参考 | MIT 候选 |
| 数据看板 | [Tremor](https://github.com/tremorlabs/tremor) | KPI、趋势、统计 | Apache-2.0 候选，核对具体包 |
| 工业图表 | [Apache ECharts](https://echarts.apache.org/examples/zh/index.html) | 拓扑、趋势、热力图、地图 | Apache-2.0 候选，地图/插件另查 |
| 官网动效 | [Magic UI](https://github.com/magicuidesign/magicui) | 产品宣传、动画 | MIT 候选，Pro 另计 |
| 交互动效 | [Motion Primitives](https://github.com/ibelick/motion-primitives) | 轻量交互反馈 | MIT 候选 |
| 创意视觉 | [Aceternity UI](https://ui.aceternity.com/) | 落地页动效 | 免费组件不等于无条件开源；核对商业成品及再分发条款 |
| 创意视觉 | [React Bits](https://reactbits.dev/) | 动态背景、文字动画 | 核对额外许可限制；不直接作为组件库再分发 |
| 图标 | [Iconify](https://icon-sets.iconify.design/) / [Lucide](https://lucide.dev/) | 统一图标语义 | 每个图标集分别核对 |
| 设计原型 | [Penpot](https://penpot.app/) | 设计系统、原型、自部署候选 | 核对服务端及素材许可；部署另验 |
| 新增组件 | [ReUI](https://github.com/keenthemes/reui) | shadcn 生态数据表格、交互模式 | 上游 README 标称 MIT；尚未固定版本 |
| 插图 | [unDraw](https://undraw.co/) | 空状态、引导页 | 自定义许可；核对再分发、合集限制 |

参考：[shadcn MCP 文档](https://ui.shadcn.com/docs/mcp)、[UIForge 前端规则](../04_agents/AGENTS.frontend.md)、[UI 验收清单](../08_smoke_checklists/ui_smoke_checklist.md)。

## 采用顺序

1. 优先目标项目现有设计 tokens 和组件；确认缺口后再选择外部资源。不得强制所有项目采用 React。
2. 优先 shadcn 基础组件 + 单一后台模板参考 + ECharts/Tremor 按需求选用；官网动效与工业操作页面分开。
3. 固定上游 URL、commit/tag、文件路径、许可证原文及第三方 NOTICE；记录组件来源、依赖版本、是否允许商业成品、修改及再分发。免费访问不等于授权。
4. Codex MCP 仅在人工确认 registry 来源、权限及目标项目范围后启用；先读取组件信息，再审查生成代码和依赖，不自动执行不明安装脚本。不上传秘密或现场数据。
5. 先在独立分支使用合成数据试点；检查响应式、键盘、焦点、对比度、中文长文本、状态非单色表达、减少动效、构建体积及性能。UI 改动不得改变业务逻辑、权限、设备 I/O、生产部署。
6. 记录 simulated / VM verified / real-device verified / field verified 的实际证据及回滚方法；未完成验证保持候选。

## Codex 接续任务（建议，不执行）

读取目标项目 AGENTS 与 UIForge 规则，列出现有组件、tokens 和设计缺口。仅从上述候选中选择最小资源集；先提交来源/许可/版本清单和方案，再进行独立 mock 原型及验收。不要同时引入多个重复组件框架，不得将商业模板或受限素材复制到公开仓库。若现有实现足够，优先不引入依赖。

## 采购原则

免费可商用优先；付费仅在有明确缺口、可验证节省、清楚的多端/商业授权、维护和退出机制时考虑。永久使用、永久更新、永久在线服务分别评估。折扣不构成采用理由。

## 限制

本轮仅记录研究线索。除上游自述外，尚未逐项复核固定提交许可证、传递依赖、无障碍或性能，不代表产品采用、生产安全认证或第三方授权完成。