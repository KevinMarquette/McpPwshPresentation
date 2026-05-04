# Beyond the Prompt — Presentation Outline

**Session:** 90 minutes, ~3:00–4:30pm, interactive/live-coding

The arc: *copy-pasting commands from ChatGPT* → *understanding MCP as a protocol* → *building one in PowerShell live* → *hardening it for real ops use*.

---

## Act 1 — The Pain (5 min) · *persona: non-technical, curious*

**Goal:** Anchor everyone, regardless of background, in a problem they've personally felt.

- Cold open: a relatable scene — "You ask ChatGPT to help fix a server. It gives you a PowerShell command. You copy it. You run it. You paste the output back. You repeat."
- The copy-paste loop is the gap between "AI can think" and "AI can act"
- Why not just let the LLM run the command? → the fear: arbitrary execution, no guardrails, no audit trail
- The thesis of the talk: there's a standard way to close that gap safely, and you can build one yourself in PowerShell in the next hour

---

## Act 2 — What Even Is MCP? (10 min) · *persona: beginner, "I use Claude Desktop"*

**Goal:** Give the mental model before any code.

- Analogy-first: MCP is the "USB-C port for LLMs" — a standard plug so any model can talk to any tool
- Who made it, when, why it matters (Anthropic, late 2024, now broadly adopted)
- The three roles: **Host** (Claude Desktop, VS Code, Cursor) · **Client** (inside the host) · **Server** (the thing you'll build)
- What a server can offer: **Tools** (functions the LLM can call), **Resources** (data it can read), **Prompts** (reusable templates) — we're focusing on Tools today
- Demo moment: show an MCP server *already working* in Claude Desktop or VS Code — type a prompt, watch the tool get called, watch the result flow back. "Keep this picture in your head — we're about to build the thing on the right side of that arrow."

---

## Act 3 — Under the Hood (10 min) · *persona: getting-started developer*

**Goal:** Demystify. MCP is not magic, it's a text protocol you can read with your eyes.

- Transports: stdio (simplest), HTTP/SSE (for remote). We're doing stdio — the server is just a process reading lines from stdin and writing lines to stdout
- It's JSON-RPC 2.0 — show one request/response pair on screen, read it out loud
- The handshake: `initialize` → `tools/list` → `tools/call`
- Walk through a real exchange *by hand* (paste JSON into a terminal running the server, read the responses). This is the "oh, that's all it is?" moment.
- Key takeaway: **"If you can read a line and write a line, you can write an MCP server. PowerShell can read a line and write a line."**

---

## Act 4 — Hello, MCP (15 min) · *persona: mid-level PowerShell scripter*

**Goal:** Build the skeleton live. Everyone gets a working echo/ping server running on their machine.

- Start from an empty `.ps1` — no frameworks, no modules
- The main loop: `while ($true) { [Console]::In.ReadLine() ... [Console]::Out.WriteLine(...) }`
- Parsing JSON-RPC requests, constructing responses
- Implement `initialize` — return server info and capabilities (show the static JSON approach from `initialize.json`)
- Implement `tools/list` — return one tool so we have something to call
- Wire it into Claude Desktop / VS Code config, restart, and watch it handshake
- **Checkpoint demo:** the LLM can now *see* our server but can't call anything yet

---

## Act 5 — Your First Tool (15 min) · *persona: mid-level, ready for the payoff*

**Goal:** The LLM actually runs PowerShell on the user's machine through your server.

- Add `Get-Weather` as the canonical example (the one already in `SimpleMCPServer/`) — it's mocked, safe, and obviously a function call, not arbitrary execution
- Implement `tools/call`: routing by name, passing arguments, formatting the response content
- The response shape: `{ content: [{ type: "text", text: "..." }] }` — why this shape, what else is possible
- Live demo: ask the LLM "what's the weather in Seattle?" — watch it call your PowerShell function
- **The moment to pause and make explicit:** "You just gave an LLM the ability to run a PowerShell function on your machine. Everything from here is about making that *safe and useful at scale.*"

---

## Act 6 — Making It Real (15 min) · *persona: advanced, thinking about ops*

**Goal:** Move from toy to tool. This is where the "custom LLM actions" promise lands.

- **Input schemas are your security boundary.** A typed schema with `enum`/`pattern`/`required` is what stops arbitrary execution. Contrast: "run any command" tool (bad) vs. "restart this one service from this allowed list" tool (good).
- **Logging:** stdio servers can't print debug output — it corrupts the protocol. Show the file-log pattern already in `MCPServer.ps1`.
- **Error handling:** JSON-RPC error codes, what the LLM sees when a tool fails, how to give the LLM useful feedback so it can recover vs. just retry blindly
- **Adding a second tool live** (audience picks? a lookup tool, a status-check tool — something that actually reads real state)

---

## Act 7 — Production Patterns (10 min) · *persona: expert, already thinking "how do I ship this"*

**Goal:** The "take this home" layer. Concrete ideas for tools they'd actually build Monday morning.

- Real-world tool ideas for IT/ops audiences: AD user lookups, ticket creation, change approvals, inventory queries, log searches, runbook triggers
- The principle: **constrain what the tool can do, not what the user can ask.** The LLM is the user interface; the tool is the safety rail.
- Approval patterns: tools that propose actions vs. tools that execute them
- Distribution: sharing an MCP server with your team (repo, config snippet, signed scripts)
- Testing: exercising your server via raw JSON-RPC without an LLM in the loop
- Where to go next: the broader MCP ecosystem (resources, prompts, HTTP transport, auth)

---

## Act 8 — Close (5 min)

- Recap the arc: copy-paste pain → protocol → working server → real tools
- The one takeaway slide: *"You don't need a framework. You need a loop, a switch statement, and a tight input schema."*
- Sponsors thanks
- Feedback / Q&A / "come find me"

---

## Timing & flex notes

| Act | Target | Cuttable? |
|---|---|---|
| 1. Pain | 5 | No — this is the hook |
| 2. What is MCP | 10 | No |
| 3. Under the hood | 10 | Trim the hand-typed demo if short on time |
| 4. Hello MCP | 15 | No — this is the core build |
| 5. First tool | 15 | No — this is the payoff |
| 6. Making it real | 15 | **Yes** — drop the second live tool if running long |
| 7. Production | 10 | **Yes** — can compress to 5 |
| 8. Close | 5 | No |
| **Total** | **85** | leaves 5 min buffer for Q&A interruptions |

---

## Structural notes

1. **Put the "it works" moment as early as possible.** Act 4's handshake demo is your first "applause moment" — don't let the protocol theory in Act 3 push it past the 30-minute mark or you'll lose the non-technical folks.
2. **Repeat the "USB-C for LLMs" analogy** — use it as a callback at least twice (Act 2 intro, Act 7 close). It's sticky and gives beginners something to quote in the hallway.
3. **The security beat in Act 6 is the talk's thesis.** That's where the abstract title ("custom LLM actions without arbitrary execution") becomes concrete. Give it room.
4. **Have a cold-path demo ready.** If live coding breaks (it always does), the `SimpleMCPServer/` folder as it stands today is your fallback — you can pivot to "let me show you the finished version and walk through it" without losing the audience.
