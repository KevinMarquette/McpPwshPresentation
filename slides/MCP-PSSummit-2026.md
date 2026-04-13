---
marp: true
theme: summit-2026
paginate: true
---

<!-- _class: title -->
# <span class="gradient-text">Beyond the Prompt</span>

## Leveraging MCP and PowerShell for Custom LLM Actions

<p class="name">Kevin Marquette</p>
<p class="handle">@kevinmarquette</p>

---

<!-- _class: sponsors -->
<!-- _paginate: skip -->

# Thanks!

<!--
Sponsor thank-you up front while everyone is still paying attention.
-->

---

<!-- ============================================================ -->
<!-- ACT 1 — THE PAIN                                              -->
<!-- persona: non-technical, curious                               -->
<!-- ============================================================ -->

# The Copy-Paste Loop

> You ask ChatGPT to help fix a server.
> It gives you a PowerShell command.
> You copy it. You run it. You paste the output back.
>
> You repeat.

---

# The Gap

## AI can <span class="primary">think</span>.

## AI can't <span class="quaternary">act</span>.

<div class="small muted">At least, not on your machine. Not yet.</div>

---

# "Just Let It Run the Command!"

The obvious answer — and the scary one.

<div class="callout tertiary">

### 🚨 The Problem

- Arbitrary execution
- No guardrails
- No audit trail
- No way to say *"only these things"*

</div>

---

# There's a Better Way

## <span class="gradient-text">MCP</span>

A standard protocol for giving LLMs <span class="primary">controlled</span> access to your tools.

*And we're going to build one together. In PowerShell. In the next hour.*

---

<!-- ============================================================ -->
<!-- ACT 2 — WHAT EVEN IS MCP?                                     -->
<!-- persona: beginner, "I use Claude Desktop"                     -->
<!-- ============================================================ -->

<!-- _class: title -->
# MCP is a <span class="primary">USB-C port</span> for LLMs

## One standard plug. Any model, any tool.

---

# Model Context Protocol

<div class="primary-list">

- **Open protocol** released by Anthropic in late 2024
- Supported by Claude, ChatGPT, Cursor, VS Code, Windsurf, and more every month
- **Open spec** — anyone can build a client or server
- **No lock-in** — one server works with every host that speaks MCP
- **Growing ecosystem** — thousands of community servers already exist (GitHub, Slack, databases, cloud APIs, …)

</div>

---

# Three Roles

<div class="primary-list">

## Host
Claude Desktop, VS Code, Cursor — the app the human is using

</div>

<div class="secondary-list">

## MCP Client
The piece inside the host that speaks MCP

</div>

<div class="quaternary-list">

## MCP Server
The thing **you** build — exposes tools the LLM can call

</div>

![Host to MCP component relationship](mcp-flow.png)

---

# What an MCP Server Offers

| Feature | What it is | Today |
|---|---|---|
| **Tools** | Functions the LLM can call | ✓ |
| **Resources** | Data the LLM can read | |
| **Prompts** | Reusable prompt templates | |

<div class="small muted center">We're focused on Tools — that's where the PowerShell lives.</div>

---

# Let's See One in Action

*(live demo: existing MCP server in Claude Desktop)*

<div class="secondary-list">

1. Prompt → LLM decides to use a tool
2. LLM sends a call → MCP server
3. Server runs code → returns a result
4. LLM reads the result → answers you

</div>

**Keep this picture in your head.** We're about to build the server side.

---

<!-- ============================================================ -->
<!-- ACT 3 — UNDER THE HOOD                                        -->
<!-- persona: getting-started developer                            -->
<!-- ============================================================ -->

<!-- _class: title -->
# It's Not Magic

## It's <span class="primary">JSON</span> over <span class="secondary">stdin/stdout</span>.

---

# Transports

<div class="primary-list">

## stdio
A process reading lines from stdin, writing lines to stdout.
**We're doing this one.**

</div>

<div class="tertiary-list">

## HTTP + SSE
For remote servers. Same protocol, different pipes.

</div>

---

# JSON-RPC 2.0

A request:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/list"}
```

A response:

```json
{"jsonrpc":"2.0","id":1,"result":{"tools":[...]}}
```

*That's the entire wire format.*

---

# The Conversation

<div class="secondary-list">

1. Client starts the server process
2. Client sends `initialize` → server returns capabilities
3. Client sends `tools/list` → server returns tool definitions
4. User asks a question → LLM decides to call a tool
5. Client sends `tools/call` → server runs, returns result
6. Repeat forever (or until `exit`)

</div>

---

<!-- _class: title -->
# <span class="gradient-text">Read a line.</span>
# <span class="gradient-text">Write a line.</span>

## PowerShell can do that.

---

<!-- ============================================================ -->
<!-- ACT 4 — HELLO, MCP                                            -->
<!-- persona: mid-level PowerShell scripter                        -->
<!-- ============================================================ -->

<!-- _class: title -->
# <span class="primary">Part 1:</span> Hello, MCP

## Let's build the skeleton.

---

# The Main Loop

```powershell
while ($true) {
    $line = [Console]::In.ReadLine()
    if ($line -eq 'exit') { break }

    $response = Invoke-JsonRpcRequest -RequestJson $line
    [Console]::Out.WriteLine($response)
}
```

**That's it.** The rest is just parsing and routing.

---

# Routing by Method

```powershell
$request = $line | ConvertFrom-Json -Depth 10 -AsHashtable

$result = switch ($request.method) {
    'ping'       { @{} }
    'initialize' { ... }
    'tools/list' { ... }
    'tools/call' { ... }
    default      { throw "Not implemented: $($request.method)" }
}
```

One `switch` statement is your entire protocol handler.

---

# `initialize` — The Handshake

```json
{
  "protocolVersion": "2025-03-26",
  "capabilities": { "tools": { "listChanged": false } },
  "serverInfo": {
    "name": "Demo Weather Server",
    "version": "1.0.0"
  },
  "instructions": "This server provides weather info."
}
```

<div class="small muted">Load it from a static JSON file. It never changes at runtime.</div>

---

# `tools/list` — The Menu

```json
{
  "tools": [{
    "name": "Get-Weather",
    "description": "Get current weather for a location",
    "inputSchema": {
      "type": "object",
      "properties": {
        "location": { "type": "string" }
      },
      "required": ["location"]
    }
  }]
}
```

*The LLM sees this and decides when to call each tool.*

---

# Wire It Up

Claude Desktop / VS Code config:

```json
"weather": {
  "type": "stdio",
  "command": "pwsh",
  "args": ["-Command", "MCPServer.ps1", "-Start"]
}
```

<div class="callout primary">

### ✓ Restart the host. Watch the handshake happen.

</div>

---

# Checkpoint

<div class="callout gradient">

### 🎉 The LLM can now see our server.

It just can't call anything yet.

</div>

---

<!-- ============================================================ -->
<!-- ACT 5 — YOUR FIRST TOOL                                       -->
<!-- persona: mid-level, ready for the payoff                      -->
<!-- ============================================================ -->

<!-- _class: title -->
# <span class="primary">Part 2:</span> Your First Tool

---

# `Get-Weather`

```powershell
function Get-Weather {
    [CmdletBinding()]
    param([string]$Location)

    @{
        Location           = $Location
        TemperatureCelsius = Get-Random -Min 15 -Max 30
        Condition          = 'Partly Cloudy'
        HumidityPercent    = Get-Random -Min 40 -Max 80
    }
}
```

*Mocked — but it's a real PowerShell function.*

---

# `tools/call` Routing

```powershell
function Invoke-Tool {
    param([string]$ToolName, [hashtable]$Arguments)

    $output = switch ($ToolName) {
        'Get-Weather' { Get-Weather @Arguments }
        default       { throw "Tool [$ToolName] not implemented" }
    }

    @{
        content = @(@{
            type = 'text'
            text = $output | ConvertTo-Json -Depth 10 -Compress
        })
    }
}
```

---

# The Response Shape

```json
{
  "content": [
    { "type": "text", "text": "..." }
  ]
}
```

<div class="tertiary-list">

- `text` — most common
- `image` — base64 encoded
- `resource` — pointer to something bigger

</div>

---

# Demo Time

## *"What's the weather in Bellevue?"*

<div class="small muted center">Fingers crossed 🤞</div>

---

<!-- _class: title -->
# You just gave an LLM the ability to <span class="primary">run PowerShell</span>.

## Everything from here is about making that <span class="quaternary">safe at scale</span>.

---

<!-- ============================================================ -->
<!-- ACT 6 — MAKING IT REAL                                        -->
<!-- persona: advanced, thinking about ops                         -->
<!-- ============================================================ -->

<!-- _class: title -->
# <span class="primary">Part 3:</span> Making It Real

---

# Input Schemas Are Your Security Boundary

<div class="callout tertiary">

### 🚫 Bad

`Invoke-Expression $Command` — arbitrary execution

</div>

<div class="callout primary">

### ✓ Good

`Restart-Service -Name` from an **enum** of allowed services

</div>

**The LLM decides *when* to call. You decide *what's callable*.**

---

# Schemas as Contracts

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "service": {
        "type": "string",
        "enum": ["Spooler", "W32Time", "BITS"]
      }
    },
    "required": ["service"]
  }
}
```

The LLM **cannot** ask for a service that's not in your list.

---

# You Can't `Write-Host`

## stdout **is** the protocol.

Anything you print corrupts the JSON-RPC stream. The server dies silently.

```powershell
function Out-Log {
    param([string]$Message)
    $logFile = "$PSScriptRoot\MCPServer.log"
    Add-Content -Path $logFile -Value "$(Get-Date -Format o) $Message"
}
```

**Log to a file. Always.**

---

# Errors That Help the LLM

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "error": {
    "code": -32603,
    "message": "Service 'Spooler' not found on host DB01"
  }
}
```

<div class="callout secondary">

### Specific errors → LLM recovers.
### Generic errors → LLM retries blindly.

</div>

---

# Live: Add Another Tool

*(audience picks)*

<div class="quaternary-list">

- `Get-ServiceStatus`
- `Get-OpenConnections`
- ... or suggest something simple

</div>

---

<!-- ============================================================ -->
<!-- ACT 7 — PRODUCTION PATTERNS                                   -->
<!-- persona: expert, "how do I ship this"                         -->
<!-- ============================================================ -->

<!-- _class: title -->
# <span class="primary">Part 4:</span> Production

---

# Tools You'll Actually Build

<div class="quaternary-list">

- **AD lookups** — *"who is this user and what groups are they in"*
- **Ticket creation** — *"file a ServiceNow incident for this"*
- **Change approvals** — *"is this server under a change freeze"*
- **Inventory** — *"what servers are in the prod web pool"*
- **Log searches** — *"find errors for correlation ID X"*
- **Runbook triggers** — *"restart the known-flaky service"*

</div>

---

# Design for Agents

<div class="primary-list">

## Don't expose full APIs

AIP agents are not going to write complex JSON bodies.
They want simple inputs.
Wrap them in tools that do one thing well.

</div>

---

# Testing With the MCP Inspector

You don't need an LLM to test your server.

```bash
npx @modelcontextprotocol/inspector pwsh -NoLogo -NoProfile -Command './/MCPServer.ps1 -Start'
```

- Visual UI for listing tools, sending requests, viewing responses
- No client config needed — just point it at your server

---

# Sharing With Your Team

<div class="secondary-list">

- Git repo with the server + tools
- A config snippet for their client of choice
- A `README.md` showing what each tool does *and doesn't* do

</div>

---

# Where to Go Next

<div class="primary-list">

- **Resources** — expose read-only data to the LLM
- **Prompts** — reusable prompt templates
- **HTTP transport** — host it remotely for the whole team
- **OAuth** — authenticate individual users
- **Sampling** — let your server ask the LLM questions

</div>

<div class="small muted center">modelcontextprotocol.io for the full spec</div>

---

<!-- ============================================================ -->
<!-- ACT 8 — MCP.SDK MODULE                                        -->
<!-- persona: mentor, "there's a better way"                       -->
<!-- ============================================================ -->

<!-- _class: title -->
# <span class="primary">Part 5:</span> The MCP.SDK Module

---

# From Scripts to a Module

We built everything from scratch — now let's skip the boilerplate.

<div class="secondary-list">

- `Install-Module MCP.SDK`
- Drop PowerShell scripts into a `tools/` folder
- Comment-based help becomes your tool schema
- `Start-McpServer` handles the rest

</div>

<div class="callout primary">

### MCPServerPS Module

Is a different module covered earlier today: https://github.com/daxian-dbw/MCPServerPS

</div>

---

# A Tool Is Just a Script

```powershell
<#
.SYNOPSIS
    Retrieves a single incident by its ID
.DESCRIPTION
    Loads the full record for a specific incident,
    including all notes and metadata.
#>
[CmdletBinding()]
param(
    # ID of the incident to retrieve
    [Parameter(Mandatory)]
    [string]$IncidentId
)
```

Parameters, types, and descriptions → auto-generated `inputSchema`.

---

# Auto-Discovery in Action

```text
my-server/
├── tools/
│   ├── Get-Incident.ps1
│   ├── Search-Incidents.ps1
│   └── Create-Incident.ps1
└── resources/
    └── ...
```

```powershell
Start-McpServer -Path ./my-server -Wait
```

No `toolslist.json`. No `Invoke-Tool` switch. Just scripts.

---

# What the Module Handles

<div class="quaternary-list">

- **JSON-RPC loop** — stdio and HTTP transports
- **Tool discovery** — scans `tools/` and builds schemas from `Get-Help`
- **Parameter validation** — types and mandatory flags enforced
- **Resources & Prompts** — same convention-based discovery

</div>

<div class="small muted center">github.com/KevinMarquette/pwsh.mcp.sdk</div>

---

<!-- ============================================================ -->
<!-- ACT 9 — CLOSE                                                 -->
<!-- ============================================================ -->

# The Arc

<div class="secondary-list">

1. **Copy-paste pain** — the gap between thinking and doing
2. **A standard protocol** — JSON-RPC over stdio
3. **A working server** — built live in PowerShell
4. **Real tools, safely** — schemas as guardrails

</div>

---

<!-- _class: title -->
# <span class="gradient-text">You don't need a framework.</span>

## You need <span class="primary">a loop</span>, <span class="secondary">a switch</span>, and <span class="quaternary">a tight input schema</span>.

---

<!-- _class: sponsors -->
<!-- _paginate: skip -->

# Thanks!

<!--
Sponsor slide repeated at the end before the thank-you.
-->

---

<!-- _class: title -->
# <span class="gradient-text">THANK YOU</span>

## <span class="primary">Feedback</span> is a <span class="quaternary">gift</span>

<p class="name">Please review this session via the mobile app</p>
<p class="handle">Questions? Find me @kevinmarquette</p>
