<p align="center">
  <img src="assets/hero.png" alt="Octo, the Octoque octopus, with Instagram, TikTok, YouTube, Facebook, LinkedIn, X, Threads, Bluesky, Pinterest, Google and Reddit" width="720">
</p>

<h1 align="center">Octoque: post everywhere by asking your AI</h1>

<p align="center">
  Tell Claude, ChatGPT, Cursor or Gemini what to post. Octoque schedules it to 11 platforms,<br>
  each at the hour its audience is most active, and nothing goes out without your yes.
</p>

<p align="center">
  <a href="https://claude.ai/directory/octoque"><b>Add to Claude</b></a> ·
  <a href="https://octoque.com/agents">Other AI apps</a> ·
  <a href="https://octoque.com/signup">Start your free trial</a>
</p>

---

## What it feels like

You write one caption. Your assistant does the rest:

<p align="center">
  <img src="assets/claude-chat.png" alt="Claude schedules a mango lassi video to Instagram, TikTok and YouTube at each platform's golden hour after asking permission" width="640">
</p>

Things people ask:

- "Schedule this video to Instagram, TikTok and YouTube Shorts at golden hour this week."
- "Turn this blog post into a LinkedIn post and an X thread, and schedule both for tomorrow."
- "Plan next week: one post a day on Threads and Bluesky. Save them as drafts so I can check."
- "What didn't post this week, and why? Retry anything that can go again."
- "How did yesterday's Reel do compared with the TikTok?"

## Why creators use it

- **One post, 11 platforms.** Instagram, TikTok, YouTube, LinkedIn, X, Facebook, Threads, Pinterest, Bluesky, Reddit
  and Google Business Profile, with a caption written for each.
- **Golden hour, every time.** Each platform gets its own best hour for your audience, not one time for all of them.
- **You stay in charge.** Your assistant shows you the post, platforms and times first, and only schedules it after
  you say yes. For TikTok it asks who should see it.
- **Told within minutes if something fails,** with the reason in plain words and a one-step retry.
- **Results in one place:** views, likes, comments and shares per platform.

Try Octoque free for 7 days (a card is required). Plans and prices: [octoque.com/pricing](https://octoque.com/pricing).

## Set it up

**Claude (claude.ai, desktop and phone):** open [Octoque in the Claude directory](https://claude.ai/directory/octoque)
and choose **Connect**. Sign in to Octoque and you're done. Step-by-step guides for every app:
[octoque.com/agents](https://octoque.com/agents).

The rest of this page is for agents that install skills and plugins from this repo.

## Install the skill and plugins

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
