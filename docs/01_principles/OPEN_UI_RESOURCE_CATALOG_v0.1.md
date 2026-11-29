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

## 增量研究：拓扑、产品宣传及更多免费资源（2026-11-29）

| 资源 | 用途 | 采用限制 |
|---|---|---|
| [React Flow](https://reactflow.dev/) | 可交互节点、边、拓扑和工作流画布；适合网络/设备关系可视化原型 | 官方标称 MIT；Pro 模板另查；不把前端图形当作实际网络或消防拓扑证据 |
| [Tabler Icons](https://github.com/tabler/tabler-icons) | 统一工业、网络、设备及通用 SVG 图标 | 上游标称 MIT；统一图标尺寸和语义，保留许可 |
| [Preline](https://github.com/htmlstreamofficial/preline) | Tailwind 后台和表单备选 | MIT 与 Fair Use 条款均需核对；不与现有组件库重复引入 |
| [Screenshot Studio](https://github.com/opennookorg/screenshot-studio) | 产品截图、设备框、宣传图及动图 | 上游自述免费开源；固定版本许可和数据流待核对，优先本地/自托管合成素材 |
| [Shotcandy](https://shotcandy.app/about/) | 产品截图、社交宣传图、代码截图 | 官方自述浏览器端免费开源；敏感内容不上第三方服务，验证许可及数据流 |
| [Appsmith](https://github.com/appsmithorg/appsmith) / [ToolJet](https://github.com/ToolJet/ToolJet) | 内部低代码工具原型 | 仅研究候选，社区/企业功能与许可证分别检查；不直接连接生产工业网络或数据库 |

补充 ReUI：官方文档 https://reui.io/docs 区分免费组件、Pro blocks/icons 和需登录的免费 MCP。任何 MCP 连接均需单独授权和权限检查。以上仍是未安装、未集成的候选。
