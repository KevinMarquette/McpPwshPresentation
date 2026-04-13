# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a PowerShell Summit 2026 presentation repo for the talk "Beyond the Prompt: Leveraging MCP and PowerShell for Custom LLM Actions" (Monday April 13, 2026, 3:00–4:30pm PDT, Room 404).

It contains two parts:
1. **`SimpleMCPServer/`** — A minimal working MCP server implementation in PowerShell (used as a live demo).
2. **`slides/`** — Marp-based slide deck, built from Markdown to PPTX/PDF/HTML.

## Build Commands (Slides)

All slide build commands run from the `slides/` directory using psake. The `build.ps1` script is the entry point.

```powershell
# Export all formats (HTML, PDF, PPTX) — default task
pwsh slides/build.ps1

# Export only PPTX
pwsh slides/build.ps1 -Task ExportPptx

# Export only HTML
pwsh slides/build.ps1 -Task ExportHtml

# Export only PDF
pwsh slides/build.ps1 -Task ExportPdf

# Clean dist/ directory
pwsh slides/build.ps1 -Task Clean

# List all available tasks
pwsh slides/build.ps1 -Help

# Bootstrap build dependencies (first time setup)
pwsh slides/build.ps1 -Bootstrap
```

**Prerequisites:** `marp` CLI must be installed globally (`npm i -g @marp-team/marp-cli`). Psake is required as a PowerShell module.

Outputs land in `slides/dist/`. Decks must have `marp: true` in their front matter to be picked up by the build.

## Slide Authoring (`slides/MCP-PSSummit-2026.md`)

This is the main presentation file. Use `slides/sample-presentation.md` as the style/component reference — it demonstrates every available CSS class and layout option for the `summit-2026` theme.

**Slide front matter:**
```yaml
---
marp: true
theme: summit-2026
paginate: true
---
```

**Key slide classes** (set via `<!-- _class: classname -->`):
- `title` — title slide with gradient background; use `<p class="name">` and `<p class="handle">` for speaker info
- `sponsors` — sponsor thank-you slide
- `no_background` — plain slide without background image

**Brand color utilities** (inline HTML spans):
- `<span class="primary">` / `<span class="secondary">` / `<span class="tertiary">` / `<span class="quaternary">`
- `<span class="gradient-text">` for gradient headline effect
- `<div class="callout primary|secondary|tertiary|quaternary|gradient">` for callout boxes
- `<div class="primary-list|secondary-list|tertiary-list|quaternary-list">` for colored bullet/numbered lists

Slide separator is `---`. Speaker notes go in HTML comments `<!-- note text -->`.

## MCP Server Architecture (`SimpleMCPServer/`)

The server implements the MCP stdio transport (JSON-RPC over stdin/stdout). Configure in an MCP client as type `stdio`, command `pwsh`, args `["-Command", "SimpleMCPServer\\MCPServer.ps1", "-Start"]`.

**File roles:**
- `MCPServer.ps1` — main loop; reads JSON-RPC from stdin, routes methods, writes responses to stdout; logs to `MCPServer.log`
- `initialize.json` — static response for the MCP `initialize` handshake (server capabilities and info)
- `toolslist.json` — static JSON returned for `tools/list` (tool name, description, inputSchema)

**Adding a new tool:**
1. Add the PowerShell function to `MCPServer.ps1`
2. Add a new entry in `toolslist.json` with the tool's `name`, `description`, and `inputSchema`
3. Add a case in the `Invoke-Tool` switch in `MCPServer.ps1` to dispatch to the new function

**MCP methods handled:** `ping`, `initialize`, `tools/list`, `tools/call`, `notifications/*` (silently ignored). All others return a JSON-RPC `-32603` error.
