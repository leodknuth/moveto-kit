# MoveTo Kit (墨图 Agent 接入套件)

Public agent integration kit for **MoveTo (墨图)** — the Agent-Native infinite canvas workbench.

This repository distributes:
- **`skills/moveto/SKILL.md`** — Agent Skill for Claude Code, Codex, Cursor, Antigravity, and CodeBuddy.
- **`bin/moveto`** — Zero-dependency Node.js 20+ thin CLI talking to your local MoveTo server (`http://127.0.0.1:4310`).
- **`install.sh`** — One-line installer for macOS & Linux.

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/leodknuth/moveto-kit/main/install.sh | bash
```

This installs:
- `~/.agents/skills/moveto/SKILL.md`
- `~/.local/bin/moveto`

## MCP Setup (Recommended, Zero Subprocess)

MoveTo exposes a built-in **Streamable HTTP MCP** endpoint directly on its local server:

```json
{
  "mcpServers": {
    "moveto": {
      "url": "http://127.0.0.1:4310/mcp"
    }
  }
}
```

Per-app isolated MCP endpoints are also available for every user GenUI component and Tier 2 app package at `http://127.0.0.1:4310/mcp/apps/<appId>`.

## CLI Quick Reference

```bash
moveto health
moveto list
moveto call get_canvas_context '{"pageId":"page:page"}'
moveto call upload_doc_image --file image-arguments.json
moveto brief selection
moveto files
moveto graph my-project
moveto tree my-project
moveto read-artifact my-project/artifacts/spec.md
moveto open "moveto://canvas/my-project/my-project.tldr#page:page"
moveto genui-spec
moveto genui-health
moveto app list
moveto app help <appId>
moveto app run <appId> <action> '{"key":"value"}'
moveto docs
```

The CLI discovers tools from the running server (`127` tools in MoveTo v0.5.16). `moveto call` accepts an inline JSON object, `-` for stdin, `@file.json`, or `--file PATH` for a local JSON file, sharing identical parameters and results with MCP.

## Live API Docs (Single Source of Truth)

When MoveTo is running locally:
- Interactive Docs: `http://127.0.0.1:4310/docs`
- OpenAPI 3.1 JSON: `http://127.0.0.1:4310/openapi.json`
- Streamable HTTP MCP: `http://127.0.0.1:4310/mcp`
- GenUI Bridge & SDK Spec: `http://127.0.0.1:4310/api/genui/spec`

## License

MIT
