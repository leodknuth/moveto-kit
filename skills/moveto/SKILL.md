---
name: moveto
description: Operate MoveTo (墨图) canvases (.tldr / .tldraw) through the MoveTo MCP tools or CLI. Use for reading a canvas or selection, reviewing spatial comments, arranging shapes, or proposing reversible structural edits.
---

# MoveTo（墨图）画布操作

## 路由与自举

- 处理 `.tldr` / `.tldraw` 一律通过墨图，不另起画布应用、不直接改 JSON（除非用户明确要求看原始字节）。
- 工具契约以服务自述为准：MCP `tools/list`、`moveto --help`、`/openapi.json`、`/api/tools/catalog`。低上下文接入优先用 `/mcp?profile=compact`（或 `MOVETO_MCP_PROFILE=compact`），调 `search_moveto_tools` 按需查 Schema，传 `tool` + `callArgs` 可直接调用任意非驻留工具（或加 `&domains=<Domain>`）；compact 下调 `search_moveto_tools(tool="propose_canvas_actions", actionType="<type>")` 按需查看单个 action 字段。
- **自动唤醒**：请求读取/修改画布但 `127.0.0.1:4310` 拒连时，若 `/Applications/MoveTo.app` 存在，静默拉起一次（`open -g -a /Applications/MoveTo.app`），等待 `/api/health` 就绪（≤10 秒）后继续；未安装或超时直接回报，不起源码开发服、不循环重试。

## 读画布

1. 优先读 `<moveto_context>`（含页面、节点、选区、连线与批注）。
2. 多窗口时先 `list_canvas_windows` 再传 `windowId`，避免误读活跃窗口。
3. 截断节点（带 `…` 或 `chars`）与历史提交（`commits > 0`）调 `get_canvas_brief(shapeIds/containerId/includeHistory)` 单跳批量拉取；GenUI 状态调 `resolve_canvas_uri`，制品全文按需读取，勿反复整页重取。

## 改画布

1. 结构化变更一律走提案 Diff 供用户逐项接受/拒绝，严禁直接写盘。
2. 多节点架构/流程/分层图优先用 `layout_topology`（声明分区、节点、连线，求解器零碰撞排版；跨分区无内部边分区自动单列/单行泳道并分流同侧端口与折线通道）。
3. 复杂排版先 `dryRun: true` 查 `layoutWarnings` 与 `layoutSummary`（6 项几何指标与包围盒）再提交；不传 `outputPath` 调 `export_canvas` 可通过 MCP 原生图像块直接视觉自检。
4. 需修改已发提案时先撤回旧提案再提交（单画布仅留一个待审提案）；人类审核异步，勿同轮轮询结果。

## GenUI 与浏览器分界

- **交互组件/工作台/仪表盘/生图台/计时器/播放器/计算器/表单/可复用工具**：一律用 `create_genui_surface`（`{ x, y, w, h, title, subtitle, html, state }`），**禁用 `create_browser_pane`**；即使需本地后端 API 也由 GenUI 直接 `fetch`，禁止把 `127.0.0.1` 工作台塞进 `browser-pane`。
- **真实外部网页（需地址栏/多标签/登录）或静态 `artifacts/*.html` 报告**：才用 `create_browser_pane`。
- **原生宿主与 SDK**：GenUI 以 Open Shadow DOM 直挂画布或右侧全局栏（零 iframe），继承 `--at-*` 液态玻璃变量、同源直连 `/api/*`，全量 SDK 契约见 `get_genui_spec` / `GET /api/genui/spec`：
  - 状态与存储：`getState/setState/onState`（仅存轻量配置与记录 `id`，大体积 SVG/Base64/长文一律存 `store`）；`store.put/list/search/delete`（Node 24 SQLite + FTS5 + 中文子串，与 `put/list/search/delete_genui_doc` 同源）。
  - 语义膜与联动：`onAction` + `<script type="application/moveto-manifest+json">`（`summary/taste/namespace/collections/actions`）；`getUpstream/onUpstream`（接收全部画布图元 L1 信号及 `_shapeId/_uri/_namespace/artifactPath/sessionId/assetId` L2 句柄）；`spawn`、`pickFiles/assetUrl/openFile`、`workspace.getCurrent/onChange/navigate`（接入 `⌘[`/`⌘]`）、`dispatchAgent/resize`。
  - **Agent 推理 400 硬门禁**：`agent.mountModelPicker/getOptions/getSelection/run/stream/stop` 调用本机订阅运行时。凡调用 `agent.run`/`stream` 必须挂载 `mountModelPicker(container, opts?)`（或用 `getOptions()` 渲染模型与思考强度选择器），否则 `eval_genui_html` 与提案预检直接 `400` 阻断。
- **用户体验底线**（面向无技术基础普通用户）：① 禁手填路径/JSON/正则/端口/ID，选文件一律用 `window.moveto.pickFiles()`；② 首开即用，报错用日常人话给原因与下一步，禁吞错/假成功/堆栈；③ 界面只留控件与结果，不写需求或开发提示。
- **品牌落款**：除非用户要求隐藏，新 GenUI（画布/侧栏/Tier 2）均自然融入 `/moveto-icon.webp`（暗色 `/moveto-icon-dark.webp`，14–16px 圆角，随 `theme`/`onTheme` 切换）+ `墨图 | MoveTo` 次要文字，择优落位不遮控件、不手绘假 Logo。
- **L0/L1/L2 与对称增量编辑**：`list_genui_library`、`list_genui_dock`、`discover_user_apps`、`list_agent_chats` 与 `<global_genui>` 默认 L0/L1；`resolve_canvas_uri` 返单卡 L1 状态、`upstream` 与 `agentConfig`；`get_genui_template(id, section?)` 支持 `meta|style|markup|script|manifest|full`；单文件迭代用 `update_shape.htmlSections: { style?, markup?, script?, manifest? }` 分段替换（自动合成并过 `evaluateGenUiHtml` 门禁）。
- **Tier 2 目录应用包（`~/.moveto/apps/<appId>/`，多轮或 `>8KB` 首选）**：含 `manifest.json`（`format: "app-package"`、`entry: "dist/index.html"`、`origin: "ugc"`、可选 `serverEntry: "server.mjs"`、`permissions: ["fs"|"network"|"exec"]`）后调 `validate_app_package`；单文件可用 `promote_genui_to_app_package` 升级并保留 SQLite 命名空间，改文件自动热同步；放画布传 `create_genui_surface({ templateId, x, y })`，挂侧栏用 `mount_genui_dock({ appId })`；调用 `serverEntry` 后端须经用户明确同意并 `authorize_app_package(appId, authorized: true)`。
- **微软件调用与健康门禁**：用户应用走 `discover_user_apps`/`invoke_user_app`、`moveto app list|help|run` 或 `/mcp/apps/:appId`。提案与沉淀自动执行 400 语法/Manifest/轻 DOM 预检（可先调 `eval_genui_html`），落地后用 `get_genui_health` / `moveto genui-health` 验证零报错且无 `0×0` 媒体塌缩 `degraded`。CLI 大段 JSON 支持 `@file.json` 或 `-`（stdin）。

## 字段、授权与图式

- **字段速记**：图形/便签正文用 `text`，Markdown/Tana/GenUI 标题用 `title`；连线默认正交 `elbow` 且精准锁边（`create_arrow` 支持 `startPortRatio`/`endPortRatio`/`elbowMidPoint`）；颜色取 13 个 tldraw v5 标准值，错字段直接拒绝。
- **明确授权**：带 `authorized` 的工具会写本机配置或触发系统界面，仅用户明确要求该具体操作时才传 `authorized: true`。
- **图式选择**：层级用树，流程用泳道，系统结构用分层框，分镜/对照用等宽网格；长文写 Markdown 制品再引用，勿硬塞卡片。

## 排障

技能、CLI 或 MCP 缺失时，读取 https://github.com/leodknuth/moveto-kit 引导修复；墨图自带 Node.js 运行时，无需另装。
