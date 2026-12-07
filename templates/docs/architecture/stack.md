# Tech stack (locked)

Pin versions where they matter.

<!-- GENESIS:FILL — the interview writes one row per layer this project
actually has, using the columns below. Nothing is pre-listed on purpose: a web
app, a CLI, a mobile app, and an embedded target have different layers. -->

| Layer | Choice | Version | SDK import module |
| ----- | ------ | ------- | ----------------- |

> For every vendor row, name the **one module** that imports its SDK
> (`skills/clean-code`, Vendor isolation).

## MCP & external tools

<!-- GENESIS:FILL — which MCP servers / external tools this repo wires up -->

| Tool / MCP server | Purpose | Notes |
| ----------------- | ------- | ----- |
| `{{...}}`         |         |       |

> The same MCP server serves every agent, but **each tool reads its own config
> file** (Claude Code: root `.mcp.json` · others: their own) — wire it per tool
> in use, and keep this table as the one place that lists them.
