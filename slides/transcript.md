# Beyond the Prompt — Presentation Transcript

**Kevin Marquette · PowerShell Summit 2026 · Monday April 13, 3:00–4:30pm PDT**

---

## [Title Slide]

Hey everyone, thanks for being here. I'm Kevin Marquette, and this talk is called "Beyond the Prompt: Leveraging MCP and PowerShell for Custom LLM Actions."

Before we get rolling — let's give a quick thanks to our sponsors. These events don't happen without them.

---

## [Sponsors]

*(pause for sponsor slide)*

Alright, let's get into it.

---

## Act 1 — The Pain

### [The Copy-Paste Loop]

So here's a scene I think everyone in this room has lived through.

You ask ChatGPT — or Claude, or Copilot, whatever your flavor is — to help you fix a server. It gives you a PowerShell command. You copy it. You switch over to your terminal. You run it. You copy the output. You switch back to the chat. You paste it. And then it gives you the *next* command.

And you do it again. And again. And again.

That is the copy-paste loop, and it is the daily reality for a lot of us right now.

---

### [The Gap]

Here's the thing — AI can *think*. It's really good at reasoning about problems, suggesting commands, interpreting error output. But AI can't *act*. At least, not on your machine. Not yet.

There's this gap between what the LLM can figure out and what it can actually do. And right now, *you* are the gap. You are the human middleware copying text between two windows.

---

### ["Just Let It Run the Command!"]

Now, the obvious question is — why not just let it run the command? Why not hook the LLM up to your terminal directly?

And look, that's the scary answer. Because if you do that naively, you get:

- Arbitrary execution — the LLM can run *anything*
- No guardrails — there's nothing constraining what it does
- No audit trail — you don't know what it ran or why
- No way to say "only these things" — it's all-or-nothing

That's not a tool. That's a liability.

---

### [There's a Better Way]

But there *is* a better way. It's called MCP — the Model Context Protocol. It's a standard protocol for giving LLMs *controlled* access to your tools. Not arbitrary execution. Controlled, constrained, auditable access.

And we're going to build one together. In PowerShell. In the next hour.

---

## Act 2 — What Even Is MCP?

### [USB-C for LLMs]

Here's the analogy I want you to hold onto for the rest of this talk: MCP is a USB-C port for LLMs.

Before USB-C, every device had its own proprietary connector. Now you've got one standard plug that works everywhere. MCP is the same idea — one standard protocol so that any model can talk to any tool.

---

### [Model Context Protocol]

So what is it concretely?

MCP is an open protocol, released by Anthropic in late 2024. Since then it's been adopted broadly — Claude, ChatGPT, Cursor, VS Code, Windsurf, and more are adding support every month.

It's an open spec. Anyone can build a client or a server. There's no lock-in. You build one server and it works with every host that speaks MCP.

And there's already a huge ecosystem out there. Thousands of community-built MCP servers for things like GitHub, Slack, databases, cloud APIs — you name it. So before you build something, it's worth checking if someone has already published one. But the real power for us is building servers for *our* internal tools — the things nobody else can build for us. That's what we're going to focus on today.

---

### [Three Roles]

There are three roles in the MCP architecture, and it's important to keep them straight.

First, the **Host**. That's the application the human is using — Claude Desktop, VS Code, Cursor. It's the thing with the chat window.

Second, the **Client**. That's the piece *inside* the host that actually speaks the MCP protocol. You usually don't have to think about this one — the host handles it.

Third, the **Server**. That's the thing *you* build. It exposes tools that the LLM can call. That's where your PowerShell lives.

---

### [What an MCP Server Offers]

An MCP server can offer three things: Tools, Resources, and Prompts.

**Tools** are functions the LLM can call. That's what we're focused on today — that's where the action is.

Resources are data the LLM can read — think of them as read-only data sources. And Prompts are reusable prompt templates. Both of those are useful, but we're keeping our focus on Tools today because that's where the PowerShell payoff is.

---

### [Let's See One in Action]

Before we start building, let me show you what the finished product looks like.

*(live demo)*

I've got an MCP server already configured in Claude Desktop. Watch what happens when I type a prompt. The LLM decides it needs to use a tool. It sends a call to the MCP server. The server runs some PowerShell code and returns a result. The LLM reads that result and uses it to answer my question.

Keep this picture in your head. We're about to build the server side.

---

## Act 3 — Under the Hood

### [It's Not Magic]

Alright, let's demystify this. MCP is not magic. It's JSON over stdin/stdout. Let me say that again — it's just text going in and text coming out.

---

### [Transports]

There are two transport options. stdio — which is the simplest — and HTTP with Server-Sent Events, which is for remote servers.

We're doing stdio. That means the MCP server is just a process. It reads lines from stdin and writes lines to stdout. That's it. Same as any PowerShell script you've ever piped data into.

---

### [JSON-RPC 2.0]

The format of those lines is JSON-RPC 2.0. Let me show you what that looks like.

Here's a request:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/list"}
```

And here's a response:

```json
{"jsonrpc":"2.0","id":1,"result":{"tools":[...]}}
```

That's the entire wire format. A JSON object goes in. A JSON object comes back. Every message has a `jsonrpc` version field, an `id` for correlating requests to responses, and either a `method` (for requests) or a `result` (for responses).

---

### [The Conversation]

The full conversation between client and server looks like this:

1. The client starts the server process
2. The client sends `initialize` — the server responds with its capabilities
3. The client sends `tools/list` — the server responds with what tools are available
4. The user asks a question — the LLM decides it needs to call a tool
5. The client sends `tools/call` — the server runs the function and returns the result
6. Repeat forever, or until the process exits

That's the whole protocol. Initialize, list tools, call tools. Everything else is details.

---

### [Read a Line. Write a Line.]

Here's the key takeaway from this section, and I want you to remember this:

If you can read a line and write a line, you can write an MCP server. And PowerShell can absolutely read a line and write a line.

---

## Act 4 — Hello, MCP

### [Let's Build the Skeleton]

Alright, time to write some code. We're going to build this from scratch — no frameworks, no modules, just PowerShell.

---

### [The Main Loop]

Here's the heart of the server. This is the main loop:

```powershell
while ($true) {
    $line = [Console]::In.ReadLine()
    if ($line -eq 'exit') { break }

    $response = Invoke-JsonRpcRequest -RequestJson $line
    [Console]::Out.WriteLine($response)
}
```

That's it. We read a line from stdin, we process it, and we write the response to stdout. Everything else we build from here is just fleshing out what happens inside `Invoke-JsonRpcRequest`.

Notice we're using `[Console]::In.ReadLine()` and `[Console]::Out.WriteLine()` — not `Read-Host` and `Write-Output`. That's deliberate. We need raw stdin/stdout access, and the `[Console]` class gives us that without PowerShell's pipeline getting in the way.

---

### [Routing by Method]

Inside that function, we parse the JSON and route based on the method name:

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

One `switch` statement. That's your entire protocol handler. Ping returns an empty hashtable. Initialize returns your server info. Tools/list returns your tool definitions. Tools/call runs the actual function. And anything else gets an error.

---

### [initialize — The Handshake]

For `initialize`, we're returning a static JSON payload. It tells the client what protocol version we speak, what capabilities we have, and some basic info about the server:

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

We load this from a file — `initialize.json`. It never changes at runtime, so there's no reason to build it dynamically.

---

### [tools/list — The Menu]

Same deal for `tools/list`. We return a JSON structure that describes every tool the server offers:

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

This is the menu. The LLM reads this, and it uses the name, description, and input schema to decide when and how to call each tool. That `inputSchema` is a JSON Schema — it tells the LLM exactly what arguments the tool takes. This is loaded from `toolslist.json`, again a static file.

---

### [Wire It Up]

Now we need to tell the client about our server. In Claude Desktop or VS Code, that's a config snippet:

```json
"weather": {
  "type": "stdio",
  "command": "pwsh",
  "args": ["-Command", "MCPServer.ps1", "-Start"]
}
```

We're saying: "This server is called `weather`. It uses stdio transport. To start it, run `pwsh` with our script."

Restart the host and... watch the handshake happen.

---

### [Checkpoint]

And there it is. The LLM can now *see* our server. If you look at the tool list in the client, you'll see "Get-Weather" listed.

It just can't call anything yet. We haven't implemented `tools/call`. Let's fix that.

---

## Act 5 — Your First Tool

### [Get-Weather]

Here's our tool function. It's a plain PowerShell function — nothing special about it:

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

Yes, it's mocked — we're returning random data. But that's the point. It's a real PowerShell function with a typed parameter that returns structured data. In a production scenario, this is where you'd call a real API. The shape is the same.

---

### [tools/call Routing]

Now we wire it up in our `Invoke-Tool` function:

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

We take the tool name and arguments from the JSON-RPC request, dispatch to the right function using splatting, and wrap the result in the MCP response format. That splatting with `@Arguments` is doing the work of mapping JSON properties to PowerShell parameters — it's clean and it scales well.

---

### [The Response Shape]

The response format MCP expects looks like this:

```json
{
  "content": [
    { "type": "text", "text": "..." }
  ]
}
```

It's an array of content blocks. Most of the time you'll use `text`, but you can also return `image` content with base64 data or `resource` pointers for larger payloads. The text type handles the vast majority of use cases.

---

### [Demo Time]

Alright, moment of truth. Let's ask the LLM: "What's the weather in Seattle?"

*(live demo)*

Watch what happens. The LLM reads the question, looks at its available tools, decides that `Get-Weather` is the right one, calls it with `location: "Bellevue"`, our PowerShell function runs, returns the data, and the LLM formats a natural-language answer from it.

The LLM didn't run an arbitrary command. It called a specific function with a specific argument, and it got back structured data. That's the difference.

---

### [The Big Moment]

Let's pause here and make something explicit.

You just gave an LLM the ability to run PowerShell on your machine.

Think about that for a second. The LLM decided to call a function. Your PowerShell code executed. The result flowed back. And the user never copied or pasted anything.

Everything from here is about making that *safe and useful at scale*.

---

## Act 6 — Making It Real

### [Input Schemas Are Your Security Boundary]

This is the thesis of the talk, so let me be really clear about it.

Here's what bad looks like: a tool that takes a `$Command` parameter and runs `Invoke-Expression`. That's arbitrary execution. The LLM can do anything. That's the thing we were scared of back in Act 1.

Here's what good looks like: a tool called `Restart-Service` where the `service` parameter is an enum — it can only be "Spooler", "W32Time", or "BITS". Nothing else. The LLM cannot ask for a service that's not in your list.

The LLM decides *when* to call a tool. You decide *what's callable*. That's the deal. That's the contract. The input schema is your security boundary.

---

### [Schemas as Contracts]

Let me show you what that looks like concretely:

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

JSON Schema gives you enums, patterns, required fields, type constraints. Use all of them. The tighter your schema, the smaller the attack surface. Think of it as parameter validation, but enforced *before* your code even runs.

---

### [You Can't Write-Host]

Quick practical gotcha — you cannot use `Write-Host` in an MCP server. You can't use `Write-Output` casually either. Stdout *is* the protocol. Anything you print that isn't a valid JSON-RPC response corrupts the stream, and the server dies silently. The client just sees garbage and disconnects.

So how do you debug? Log to a file:

```powershell
function Out-Log {
    param([string]$Message)
    $logFile = "$PSScriptRoot\MCPServer.log"
    Add-Content -Path $logFile -Value "$(Get-Date -Format o) $Message"
}
```

Log everything — every request in, every response out, every error. When something goes wrong (and it will), that log file is your best friend. This is in our server already, and I use it constantly.

---

### [Errors That Help the LLM]

When a tool fails, how you report the error matters. Look at this error response:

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

That's a *specific* error. The LLM reads that and can reason about it — maybe it should try a different host, or check if the service name is right.

Compare that to `"message": "An error occurred"`. The LLM has nothing to work with. It'll just retry the exact same call and fail the same way. Specific errors let the LLM recover. Generic errors cause blind retries.

---

### [Live: Add Another Tool]

Alright, let's put this into practice. We're going to add a second tool to the server, live.

*(audience interaction)*

What do you want to build? I've got a few suggestions — `Get-ServiceStatus`, `Get-RecentEventLog`, `Test-PortOpen` — or shout out your own idea.

*(live coding based on audience choice)*

Remember the steps: write the function in `MCPServer.ps1`, add the entry to `toolslist.json` with the name, description, and input schema, then add the case to the `Invoke-Tool` switch. Three steps. That's all it takes to give the LLM a new capability.

---

## Act 7 — Production Patterns

### [Tools You'll Actually Build]

So what would you actually build with this? Here are the kinds of tools that make sense for IT and ops teams:

- **AD lookups** — "who is this user and what groups are they in?"
- **Ticket creation** — "file a ServiceNow incident for this issue"
- **Change approvals** — "is this server under a change freeze?"
- **Inventory queries** — "what servers are in the prod web pool?"
- **Log searches** — "find errors for correlation ID X"
- **Runbook triggers** — "restart the known-flaky service"

Notice the pattern — every one of these is a *specific, bounded action*. Not "run any command." Not "do anything." Each tool does one thing, with constrained inputs.

---

### [Propose vs. Execute]

Here's a pattern I want you to take home: the difference between tools that *propose* and tools that *execute*.

A "propose" tool returns what it *would* do. The LLM shows that to the user. The user reviews it and decides whether to proceed. This is great for high-stakes operations — "here's the command I would run to restart the service, and here's the current state of that service."

An "execute" tool just does it and reports back. This is fine for reversible, low-blast-radius actions — reading data, looking things up, checking status.

My advice: start with propose. Earn your way to execute. Build trust with your team and your security folks by showing them that the LLM can't do anything they haven't approved.

---

### [Testing With the MCP Inspector]

You don't need an LLM running to test your MCP server. The MCP project provides an interactive Inspector tool that gives you a visual UI for testing.

```bash
npx @modelcontextprotocol/inspector pwsh -File ./MCPServer.ps1 -Start
```

This launches a web UI where you can browse your server's tools, send test requests with custom inputs, and see the full JSON-RPC responses — all without configuring a client. It's the fastest way to verify your server works before wiring it up to Claude or another LLM. 

---

### [Sharing With Your Team]

When you're ready to share your MCP server with your team, here's what the package looks like:

- A git repo with the server script and tools
- A config snippet they can drop into their client of choice
- A README showing what each tool does *and doesn't* do — the constraints are as important as the capabilities

---

### [Where to Go Next]

We focused on tools today, but MCP has more to offer:

- **Resources** — expose read-only data to the LLM, like config files or documentation
- **Prompts** — reusable prompt templates your server can offer
- **HTTP transport** — host the server remotely so the whole team shares one instance
- **OAuth** — authenticate individual users for multi-tenant scenarios
- **Sampling** — this is a fun one — it lets your *server* ask the LLM questions, flipping the relationship

The full spec is at modelcontextprotocol.io. I encourage you to read it — it's well-written and approachable.

---

## Act 8 — The MCP.SDK Module

### [Part 5: The MCP.SDK Module]

We just built an MCP server from scratch — the loop, the switch, the JSON-RPC plumbing. That was intentional. I wanted you to see that there's no magic. But now that you understand what's happening under the hood, let me show you how to skip the boilerplate.

---

### [From Scripts to a Module]

There's a PowerShell module called `MCP.SDK` — you can grab it from the PowerShell Gallery right now with `Install-Module MCP.SDK`. It's also on GitHub at github.com/KevinMarquette/pwsh.mcp.sdk.

The idea is simple: drop PowerShell scripts into a `tools/` folder, add comment-based help like you already do, and the module handles the rest. It reads your scripts, generates the tool list schema from your help and parameters, and runs the JSON-RPC loop for you. `Start-McpServer` is the only command you need.

---

### [A Tool Is Just a Script]

Look at this — it's just a normal PowerShell script with comment-based help. The `.SYNOPSIS` becomes the tool title. The `.DESCRIPTION` becomes the tool description. The parameters — their names, types, mandatory flags, and help message descriptions — all become the `inputSchema` automatically. You don't write JSON. You write PowerShell, and the module does the translation.

---

### [Auto-Discovery in Action]

Here's what a server looks like with the SDK. You have a folder with a `tools/` directory inside it, and each tool is just a `.ps1` file. No `toolslist.json` to maintain. No `Invoke-Tool` switch statement to update. You add a tool by adding a script. You remove a tool by deleting the file.

Then you start it with `Start-McpServer -Path ./my-server -Wait` and it handles stdin/stdout, tool discovery, parameter validation — all of it.

---

### [What the Module Handles]

To summarize what the module gives you: the JSON-RPC loop with both stdio and HTTP transports, automatic tool discovery from the `tools/` folder using `Get-Help`, parameter validation based on your types and mandatory flags, and the same convention-based discovery for resources and prompts.

It's the production version of everything we built by hand today. The source is on GitHub if you want to see how it works or contribute.

---

## Act 9 — Close

### [The Arc]

Let's trace the arc of what we covered today.

1. We started with the **copy-paste pain** — the gap between thinking and doing.
2. We learned there's a **standard protocol** for closing that gap — JSON-RPC over stdio.
3. We **built a working server** live, in PowerShell, from scratch.
4. We talked about building **real tools, safely** — using schemas as guardrails.

---

### [The Takeaway]

If you take one thing away from this talk, let it be this:

You don't need a framework. You need **a loop**, **a switch statement**, and **a tight input schema**.

That's it. That's the whole architecture. A `while` loop reads lines. A `switch` routes methods. An input schema constrains what the LLM can ask for. Everything else is just PowerShell — the stuff you already know.

---

### [Sponsors — Repeat]

Let's thank our sponsors one more time.

---

### [Thank You]

Thank you, everyone. Feedback is a gift — please review this session on the mobile app.

If you have questions, want to chat more about MCP, or want to see the demo code — come find me. I'm @kevinmarquette.

The code from today is in a public repo. Grab it, break it apart, build your own tools. And when you build something cool, let me know.

Thanks!
