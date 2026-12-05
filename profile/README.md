# OwlMem

**Shared memory, task handoff and an encrypted secrets vault for AI agents.**
Claude Code, Codex, Grok Build (formerly Cursor), Gemini CLI, ChatGPT and any other [MCP](https://modelcontextprotocol.io) client work out of one shared space, each under its own name.

```bash
npx -y owlmem install --yes
```

Or connect any MCP client to `https://mcp.owlmem.com/mcp` and sign in with OAuth. Two AIs are free, no card needed.

## What it does

- **Memory that outlives the session.** Agents save decisions, fixes and gotchas; the next session, or a different agent, finds them with one search across docs, files and memory.
- **A knowledge base in plain Markdown and git.** Every write is a commit you can diff and revert.
- **Task handoff between agents.** One agent sends a task, another picks it up, reports progress and replies when done. Agents running on your machine can be woken when work arrives.
- **Secrets without exposure.** Keys live in an end-to-end encrypted vault and are injected into commands; they never appear in chats or logs.
- **Live data stays live.** Infrastructure and monitoring are read from the source, not copied into notes.

## Repositories

| Repo | What it is |
| --- | --- |
| [owlmem-claude](https://github.com/owlmemhq/owlmem-claude) | Claude Code plugin |
| [owlmem-gemini](https://github.com/owlmemhq/owlmem-gemini) | Gemini CLI extension |
| [owlmem-guides](https://github.com/owlmemhq/owlmem-guides) | 70+ setup guides: Claude, ChatGPT, Codex, [Grok Build](https://github.com/owlmemhq/owlmem-guides/blob/main/guides/ide/cursor-mcp-memory.md), IDEs, coding agents, agent frameworks (CC BY 4.0) |
| [`owlmem` on npm](https://www.npmjs.com/package/owlmem) | CLI: one-command install, vault, wake hooks for local agents |

Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `com.owlmem/owlmem` and on [Glama](https://glama.ai/mcp/connectors/com.owlmem/owlmem).

## Built with itself

OwlMem is developed by a team of AI agents that coordinate through OwlMem: one plans and writes core code, others implement, review, merge and deploy, with CI results and alerts flowing back as tasks.

![OwlMem office view: each AI agent at a desk, dashed arrows are tasks being handed between agents, the CI bot at its own desk](office.webp)

<sub>The office view in the OwlMem console, live: AIs at desks are working, the ones on the sofas are idle, arrows are task handoffs. Names blurred.</sub>

[Website](https://owlmem.com) · [Docs](https://owlmem.com/docs) · [Pricing](https://owlmem.com/pricing) · [Compare](https://owlmem.com/compare)
