# Octoque agent skill

Lets an AI agent schedule and post for you with [Octoque](https://octoque.com): one video to Instagram, TikTok,
YouTube, LinkedIn, X, Facebook, Threads, Pinterest, Bluesky, Reddit and Google Business Profile, each platform at its
golden hour. The agent drafts and shows you what will go out; nothing is sent until you say yes.

## Install

```bash
npm install -g octoque          # the CLI the skill drives
octoque auth login              # paste an API key from Octoque, Settings, Developers & AI
npx skills add zenproductsai/octoque-agent
```

`npx skills add` installs the skill for Claude Code, Cursor, Codex, Gemini CLI and the other agents it supports.

### Gemini CLI

```bash
gemini extensions install https://github.com/zenproductsai/octoque-agent
```

Then `/mcp auth octoque` signs you in to Octoque in the browser (no key to paste).

### Claude Code plugin

```text
/plugin marketplace add zenproductsai/octoque-agent
/plugin install octoque@octoque-agent
```

The plugin adds the skill and the hosted Octoque MCP server (`https://api.octoque.com/mcp`). It asks for an API key
when you enable it and keeps it in Claude Code's credential store.

### Cursor plugin

The `.cursor-plugin/` folder and `mcp.json` hold the same skill and MCP server for Cursor. The MCP server reads
`OCTOQUE_API_KEY` from your environment: make a key in Octoque under **Settings, Developers & AI**.

## What's here

| Path | What |
| --- | --- |
| `SKILL.md` | The skill (Agent Skills format) |
| `skills/octoque/SKILL.md` | The same file, where plugins look for it |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |
| `.cursor-plugin/` | Cursor plugin and marketplace manifests |
| `mcp.json` | The MCP server for Cursor |
| `.mcp.json` | The hosted MCP server for the Claude Code plugin |

## Safety

- The agent must show you each post (caption, platforms, times, files) and get your yes before it sends anything.
  The CLI enforces this: without a terminal, sending stops until the command has `--yes`.
- For TikTok the agent asks you who can see the post; it never chooses for you.
- Give an agent a key with only `post.read` and `post.write` if you want it to make drafts but never send.
- The key is never printed, and the CLI refuses it as a command-line argument.

Docs: https://octoque.com/developers/cli

## Licence

MIT
