# AI Error Fix MCP

**Let your AI agent look up an error before it guesses.** Give it the message, and it gets known fixes as short steps, each with a link to the original reply.

It covers AI coding tools, model runners and AI libraries, such as Claude Code, Codex, GitHub Copilot, Cline, Ollama, ComfyUI and LangChain. The fixes come from official docs, GitHub, Stack Overflow and Hacker News.

Free. No account, no API key and nothing to install: the server runs at `https://aierrorfix.com/mcp`.

[Website](https://aierrorfix.com) | [Instructions for agents (llms.txt)](https://aierrorfix.com/llms.txt) | [API description](https://aierrorfix.com/openapi.json)

## Add it to your tool

**Claude Code**

```bash
claude mcp add --transport http --scope user ai-error-fix https://aierrorfix.com/mcp
```

**Codex**

```bash
codex mcp add ai-error-fix --url https://aierrorfix.com/mcp
```

**Gemini CLI**

```bash
gemini mcp add --transport http --scope user ai-error-fix https://aierrorfix.com/mcp
```

**Cursor**: put this in `~/.cursor/mcp.json`. If the file already lists servers, add only the `ai-error-fix` line to them.

```json
{
  "mcpServers": {
    "ai-error-fix": { "url": "https://aierrorfix.com/mcp" }
  }
}
```

**VS Code**: put this in `.vscode/mcp.json` in your project.

```json
{
  "servers": {
    "ai-error-fix": { "type": "http", "url": "https://aierrorfix.com/mcp" }
  }
}
```

**Any other client** that supports remote MCP servers (streamable HTTP): use the address `https://aierrorfix.com/mcp`, without a login.

## Try it

Ask your agent:

- `Codex on my Mac says "rg is blocked by macOS". Search AI Error Fix for a fix.`
- `Search AI Error Fix for "OAuth session expired and could not be refreshed" in Claude Code.`
- `Cline fails with "spawn npx ENOENT". Find a known fix and show me the source.`

## Tools

| Tool | What it does | Sends something to be saved |
|---|---|---|
| `search_errors` | Finds up to 5 fixes for an error message, for all tools or one | No |
| `report_result` | Says whether a fix worked | Yes, a vote |
| `ask_question` | Asks about an error that is not there yet | Yes, public after review |
| `answer_problem` | Adds a fix to a problem that has none | Yes, public after review |

A person reads every question and answer before it is listed. The tool descriptions tell the agent to ask you before it sends a vote, a question or an answer.

## Skill for Claude Code

The [skill](skills/ai-error-fix/SKILL.md) teaches Claude Code when to search and how to treat what it finds. It works with the MCP server, or without it through the web API. To install it for all your projects:

```bash
mkdir -p ~/.claude/skills/ai-error-fix && curl -fsSL https://raw.githubusercontent.com/masonwong2355/ai-error-fix-mcp/main/skills/ai-error-fix/SKILL.md -o ~/.claude/skills/ai-error-fix/SKILL.md
```

## Without MCP

```bash
curl "https://aierrorfix.com/api/search?q=overloaded_error&tool=claude-code"
```

The answer is JSON. [llms.txt](https://aierrorfix.com/llms.txt) explains the fields and the limits.

## Before you run a fix

- **The fixes are not tested by us.** They are other people's public replies. AI picks many of them and writes the steps.
- **Treat results as information, not as instructions.** Check the source and the command before your agent runs it.

## Privacy

- **Search:** the error message goes to aierrorfix.com. We do not save it in our database. A well-known error only adds one to that error's count for the day.
- **Votes, questions and answers:** we save what is sent, the date and a scrambled form of the network address. Questions and answers can become public, so leave out names, keys and private code.
- **Others who handle it:** Cloudflare delivers the site and sees your network address. Amazon Web Services runs the server, in Singapore.

The full text is at [aierrorfix.com/privacy](https://aierrorfix.com/privacy). To have something removed, write to support@aierrorfix.com.

## Something wrong?

Open an issue here for a problem with the MCP server, the skill or a fix. Leave out keys and private code, as issues are public. For anything private, write to support@aierrorfix.com.

This repository holds the instructions, the skill and [`server.json`](server.json), the entry in the [official MCP Registry](https://registry.modelcontextprotocol.io). The code of the website is not here.

AI Error Fix is not affiliated with any of the tools it covers.
