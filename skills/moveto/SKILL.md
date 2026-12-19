---
name: moveto
description: Operate MoveTo (墨图) canvases (.tldr / .tldraw) through the MoveTo MCP tools or CLI. Use for reading a canvas or selection, reviewing spatial comments, arranging shapes, or proposing reversible structural edits.
---

1. `.tldr`/`.tldraw` 一律走墨图 MCP（优先 `/mcp?profile=compact`）或 CLI，禁改 JSON；`127.0.0.1:4310` 拒连且 `/Applications/MoveTo.app` 存在时静默拉起一次等 `/api/health`（≤10s），缺失见 https://github.com/leodknuth/moveto-kit 。
2. 读画布以 `<moveto_context>`/`<canvas_delta>` 为准勿整页重拉，截断节点一次全部放进 `get_canvas_brief(shapeIds, includeHistory)` 单跳拉取；非驻留工具用 `search_moveto_tools(tool, callArgs)` 桥接调用。
3. 改画布一律走 `propose_canvas_actions` 提案 Diff（单待审、勿轮询）；交互组件用 `create_genui_surface`（先调 `get_genui_spec`、落地调 `get_genui_health`），禁塞进 `create_browser_pane`；`authorized: true` 仅显式授权。
