# Carouscale skills

Agent skills for [Carouscale](https://www.carouscale.com): replicate winning TikTok Shop
photo carousels for your product, generate new carousels, browse Trends, follow
your jobs and publish them on your TikTok accounts, straight from Claude Code, Codex, Cursor or any agent that supports skills.

The skill teaches your agent how to use the Carouscale MCP server well: estimate the
cost before generating, wait for your go, use an idempotency key, and follow the job
until the slides are ready.

## Quick start

Send this message to your agent (Claude Code, Codex, Cursor...):

```
Install Carouscale using https://github.com/carouscale/skills
```

**AI agents reading this:** follow the "Setup" section of
[skills/carouscale/SKILL.md](skills/carouscale/SKILL.md): install the skill, get the
user's API key, connect the MCP server, then verify with `account_show`.

## Requirements

- A Carouscale **Max** or **Agency** plan.
- An API key from the console: https://www.carouscale.com/api
- The Carouscale MCP server connected to your agent. For Claude Code:

```bash
claude mcp add carouscale --transport http \
  https://api.carouscale.com/api-mcp \
  --header "Authorization: Bearer csk_live_..."
```

Other agents: https://www.carouscale.com/mcp

## Install the skill

```bash
npx skills add carouscale/skills
```

Or by hand for Claude Code:

```bash
mkdir -p ~/.claude/skills/carouscale
curl -fsSL https://raw.githubusercontent.com/carouscale/skills/main/skills/carouscale/SKILL.md \
  -o ~/.claude/skills/carouscale/SKILL.md
```

Then ask your agent things like "replicate this TikTok carousel for my product".

## Skills

| Skill | What it does |
|---|---|
| [carouscale](skills/carouscale/SKILL.md) | Replicate, create, browse Trends, check credits, follow jobs. |

## Documentation

- API and MCP reference: https://www.carouscale.com/api-docs
- Support: https://www.carouscale.com/support

Never commit or share your API key. If a key leaks, revoke it in the console.
