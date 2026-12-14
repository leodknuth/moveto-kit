---
name: moveto
description: Operate MoveTo (墨图) canvases (.tldr / .tldraw) through the MoveTo MCP tools or CLI. Use for reading a canvas or selection, reviewing spatial comments, arranging shapes, or proposing reversible structural edits.
---

# MoveTo（墨图）画布操作

## 路由

- 处理 `.tldr` / `.tldraw` 时用墨图，不要另起画布应用，也不要直接改 JSON 文件。只有用户明确要求看原始字节时才例外。
- 工具清单、字段枚举和返回值以服务自述为准：MCP `tools/list`、`moveto --help`、`/openapi.json`。本文只写判断与顺序。
- 服务未启动时自动唤醒：当用户明确要求读取或更新墨图画布，但本机服务（`127.0.0.1:4310`）连接被拒时，若 `/Applications/MoveTo.app` 已安装，先静默后台拉起一次（`open -g -a /Applications/MoveTo.app`），等待 `/api/health` 就绪（最多 10 秒）后继续；未安装或超时则直接回报，不要起源码开发服，也不要循环重试。

## 读画布

1. 从 `<moveto_context>` 入手，它给出页面、节点正文、选区锚点、关系边与批注。
2. 多个窗口时先 `list_canvas_windows`，再把 `windowId` 传给读取类工具。不传会读到当前活动窗口，可能不是用户所指的那一个。
3. 需要某个节点的全文时按 `moveto://` URI 解析；需要制品全文时才读制品。不要反复整页重取。

## 改画布

1. 结构化改动走提议，让用户在 Diff 里逐项接受或拒绝。不要绕过提议直接落盘。
2. 多节点架构、流程或分层图用 `layout_topology`：只声明分区、节点和连线，坐标由求解器算，天然不重叠。
3. 手写坐标的复杂排版先 `dryRun: true` 看 `layoutWarnings`，再正式提交。
4. 已提交的提议若要改，先撤回旧提议再发新的；同一画布同时只应有一个待审提议。
5. 提交后人工审核是异步的，不要在同一轮反复查询结果。

## GenUI 与浏览器分界

- **创造交互式组件、工作台、仪表盘、生图台、计时器、播放器、计算器或可沉淀复用工具**：一律使用 `create_genui_surface`（字段 `{ x, y, w, h, title, subtitle, html, state }`），**不要使用 `create_browser_pane`**；哪怕需要配套本地后端 API，交互界面本身也必须用 `create_genui_surface`（前端直接 `fetch` 调接口），禁止把 `127.0.0.1` 工作台塞进 `browser-pane`。
- **打开真实外部网页 URL（需地址栏/多标签/登录）或预览静态 `artifacts/*.html` 报告**：才使用 `create_browser_pane`。
- GenUI 微应用通过 Open Shadow DOM 直接挂载为画布原生节点或右侧「组件」全局常驻栏（无 iframe 沙盒），原生继承宿主全部 `--at-*` 液态玻璃主题变量、支持同源直调 `/api/*`，并提供 `window.moveto` SDK（详见 `GET /api/genui/spec`）：
  - `getState()` / `setState(patch)` / `onState(fn)`：画布卡片轻量配置持久化至 `.tldr` 与 `okf.json`；右侧全局栏槽位跨项目持久至本地 SQLite（**数据归位**：仅存轻量配置与当前记录 `id` 引用，大体积 SVG/Base64/长文本一律存入 `store`）。
  - `store.put / list / search / delete`：基于内置 Node 24 `node:sqlite` + FTS5 的轻量文档集合底座（如灵感笔记、任务库、生图作品），支持中文子串检索，且与 MCP/CLI（`put_genui_doc` / `list_genui_docs` / `search_genui_docs` / `delete_genui_doc`）共享同一数据源。
  - `onAction(name, handler)` + `<script type="application/moveto-manifest+json">`：声明双栖微软件语义膜（`summary`、`taste`、`namespace`、`collections`、`actions`）并注册动作处理器；写一次即可同时供 UI、无头服务端与外部 Agent 调用。
  - `getUpstream()` / `onUpstream(fn)`：同构接收画布箭头或因果边连入的上游 L1 结构化信号（覆盖全部画布组件：GenUI、`markdown-doc`、`tana-node`、`file-stack`、`browser-pane`、`terminal-node`、`video`、`image`、`stash-pocket`、`section`、`frame`、`bookmark`、`embed`、`geo`、`text`、`note`），并附带 `_shapeId / _uri / _namespace / artifactPath / sessionId / assetId` 等 L2 按需下钻句柄，实现跨卡片实时联动。
  - `spawn({ title, subtitle?, html, state?, w?, h?, connect? })`：在画布唤起新 GenUI 卡片（画布卡片在右侧自动连箭头，全局侧栏落在当前画布视口中心）。
  - `pickFiles({ prompt?, multiple?, accept? })` / `assetUrl(absPath)` / `openFile(absPath, reveal?)`：唤起系统原生文件选择器获取本地绝对路径、零复制直显本地图片/音频/视频，或用系统默认应用打开。
  - `workspace.getCurrent()` / `workspace.onChange(fn)` / `workspace.navigate(target)`：零轮询实时感知当前活跃画布与页面（`{ filePath, relPath, projectName, pageId, pageName, uri }`），并一键跳转到指定项目画布、页面或 `moveto://` 图元链接（自动接入 `⌘[`/`⌘]` 视图历史栈）。
  - `dispatchAgent(prompt, payload?)` / `resize(height)`：直发右侧 Agent 会话，或按内容自适应高度。
  - `agent.mountModelPicker(container, opts?)` / `agent.getOptions(refresh?)` / `agent.getSelection(stateKey?)` / `agent.run(opts)` / `agent.stream(opts, onEvent?)` / `agent.stop(runId?)`：在组件内调用本机已安装的订阅 Agent 运行时执行推理。**硬性契约**：凡调用 `window.moveto.agent.run` 或 `stream` 的 GenUI 必须挂载宿主标准模型选择器 `mountModelPicker(container, opts?)`（或动态调用 `getOptions()` 渲染模型与思考强度选择器），自动持久化所选 `provider / model / effort` 并在 `run/stream` 省略参数时生效；缺失模型选择器的 Agent GenUI 会被 `eval_genui_html` 与提案预检直接 `400` 阻断。
- **面向普通用户的体验底线**：GenUI 默认使用者完全无技术基础、只会判断能用/不能用。① 严禁要求用户手填本地文件路径、JSON、正则、端口或 ID，选文件一律提供按钮调 `window.moveto.pickFiles()`；② 首次打开即可直接使用，失败时用自然日常语言说明原因与下一步操作，禁止吞错、假成功或展示技术堆栈；③ 界面只留功能控件与结果，不把需求描述、开发提示或技术术语写到页面上。
- **品牌生态落款**：除非用户明确要求隐藏，每个新创建的 GenUI 应用/组件（画布卡片、右侧全局侧栏组件、Tier 2 目录应用包）都应自然融入一处克制的墨图品牌落款——复用宿主同源 Logo（浅色 `/moveto-icon.webp`、深色 `/moveto-icon-dark.webp`，14–16px 圆角，随 `window.moveto.theme` 与 `window.moveto.onTheme` 切换）搭配 `墨图 | MoveTo` 次要字色文字；按当前应用布局择优落位（如宽工作台放底栏或顶栏角落、窄侧栏放底栏轻行），不遮挡交互控件、不做成喧宾夺主的大横幅，也不要手绘伪造 Logo。
- **L0 / L1 / L2 渐进式披露与对称增量编辑**：`list_genui_library`、`list_genui_dock`、`discover_user_apps`、`list_agent_chats` 与 `<global_genui>` 默认仅返回 L0/L1 轻量索引；`resolve_canvas_uri` 对单张 `genui-surface` 默认返回 L1 状态、同构 `upstream` 信号与 `agentConfig`；`get_genui_template(id, section?)` 支持 `section: "meta"`（L1 元信息）及 `style|markup|script|manifest|full`（L2 切片）。迭代单文件卡片时，可在 `update_shape` 中传对称的 `htmlSections: { style?, markup?, script?, manifest? }` 仅替换改动段落（服务端自动与原 HTML 合成并过 `evaluateGenUiHtml` 门禁），避免重传整份源码。
- **Tier 2 目录型应用包（`~/.moveto/apps/<appId>/`，多轮迭代或 `>8KB` 复杂应用首选）**：构建多文件/复杂应用或可选 Node 本地后端脚本的完整微应用时，创建含 `manifest.json`（`format: "app-package"`、`entry: "dist/index.html"`、`origin: "ugc"`、可选 `serverEntry: "server.mjs"` 与 `permissions: ["fs"|"network"|"exec"]`）的目录并调 `validate_app_package`；已有单文件组件可用 `promote_genui_to_app_package` 一键升级沉淀为目录应用包并保留原 SQLite 命名空间，随后直接通过文件系统局部编辑包内文件并自动触发画布与侧栏热同步；放上画布只需在 `create_genui_surface` 传 `{ templateId: "<appId>", x, y }`，挂侧栏用 `mount_genui_dock({ appId })`。调用含 `serverEntry` 的后端动作前，必须经用户明确同意并由 `authorize_app_package(appId, authorized: true)` 授权。
- **用户微软件独立 CLI / MCP**：用 `discover_user_apps` / `invoke_user_app`、`moveto app list|help|run` 或按组件隔离的 `/mcp/apps/:appId` 调用用户自定义组件动作，不污染系统工具表。
- 提交 GenUI 提案与沉淀时，服务端自动执行脚本语法、Manifest 与轻 DOM 预检（失败直接 `400` 阻断）；也可提前调 `eval_genui_html`，提交或挂载后通过 `get_genui_health` / `moveto genui-health`（覆盖画布卡片与右侧全局栏槽位，自动上报运行时报错与真实渲染 `0×0` 媒体塌缩 `degraded` 警告）验证前端零报错与可见媒体正常渲染。CLI 传大段 JSON 支持 `@file.json` 或 `-`（stdin）。

## 字段速记

- 图形与便签的正文是 `text`；`title` 用于 Markdown 文档、Tana 节点与 GenUI 组件。
- 连线用 `from` / `to` 引用节点 ID；`routing` 默认正交折线。
- 颜色取 13 个 tldraw v5 标准值。写错字段会被直接拒绝，不会静默丢弃。

## 需要授权的操作

带 `authorized` 的工具只写本机配置或触发系统界面。只有用户明确要求了那次具体操作，才传 `authorized: true`。不要把一次宽泛的任务当成授权。

## 图式选择

树用于层级，有序泳道用于流程，分层框用于系统结构，等宽网格用于分镜与对照。长文放进 Markdown 制品并在画布上引用，不要塞进卡片。

## 排障

技能、CLI 或 MCP 缺失时，从 https://github.com/leodknuth/moveto-kit 读取安装说明并引导修复。墨图自带 Node.js 运行时，不要求用户另装。
