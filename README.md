<img src="https://clipclip.io/mcp-icon.png" width="88" alt="ClipClip">

# ClipClip MCP

Choose, launch and grow a Roblox game from Claude, ChatGPT, Cursor, VS Code or Codex: ideas for a game to make, a free check-up of any game, your numbers and Roblox ads, and clips, thumbnails, icons and a page video made from your real gameplay.

- **Address:** `https://mcp.clipclip.io` (remote, Streamable HTTP)
- **For Claude's directory:** `https://mcp.clipclip.io/claude`, the same account and log-in, with every tool below except `make_thumbnails`, `make_icons` and `change_made` (thumbnails and icons are made in ClipClip's app; `show_made` still shows them in the chat).
- **Log-in:** OAuth with your ClipClip account. No API key, no Roblox Studio.
- **Price:** free to connect on every plan. Some features need a paid plan, and anything that spends asks you first.
- **Official MCP Registry:** `io.clipclip/mcp`
- **Guide:** [clipclip.io/mcp](https://clipclip.io/mcp)

ClipClip hosts the server; this repository holds its documentation.

## Connect it

| App | How |
|---|---|
| **Claude** (web, desktop, phone) | [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ClipClip&connectorUrl=https%3A%2F%2Fmcp.clipclip.io), press Continue, then Confirm and add. |
| **ChatGPT** (web, Business and Enterprise plans) | On chatgpt.com/plugins, press +, then Add custom MCP server. Name it ClipClip, paste `https://mcp.clipclip.io` as its URL, tick the box and press Create as a plugin. |
| **Claude Code** | `claude mcp add --transport http clipclip https://mcp.clipclip.io`, then type `/mcp`, pick clipclip and log in. |
| **Cursor** (Grok Build) | In Settings, MCP, add `https://mcp.clipclip.io`, then press Login beside clipclip. |
| **VS Code** (with Copilot) | Add the server below to `.vscode/mcp.json`, then allow it to log in when VS Code asks. |
| **Codex** | `codex mcp add clipclip --url https://mcp.clipclip.io` |

Then log in to ClipClip and press Allow.

Any other app that connects to a remote MCP server with a log-in works too:

```json
{
  "mcpServers": {
    "clipclip": {
      "url": "https://mcp.clipclip.io"
    }
  }
}
```

VS Code's `.vscode/mcp.json`:

```json
{
  "servers": {
    "clipclip": {
      "type": "http",
      "url": "https://mcp.clipclip.io"
    }
  }
}
```

## What you can ask

- "Huss Valley was made with AI. What Roblox game could we make this weekend?" (no game needed)
- "Check my Roblox game: roblox.com/games/…" (then add it to ClipClip from the chat)
- "How's my Roblox game doing, and what should I fix first?"
- "How much does this Roblox game earn a month?" (any game's link or name)
- "How are my ads doing?", "Pause my ads.", "Turn them back on at $100 a month."
- "Make 3 TikToks from my last recording."
- "Show me the thumbnails Snip made for my game."
- "Write a better name and description for my game."
- "Help me launch my Roblox game."

Snip is the AI inside ClipClip: it makes the clips and pictures, and runs and tests your Roblox ads within the monthly limit you set.

## Tools (28)

**Read** (free, nothing changes):

| Tool | What it does |
|---|---|
| `get_status` | Your account and every game's checklist, with the link that fixes each missing piece. |
| `get_trending_games` | Ideas for a game to make: what's rising on Roblox's own public charts today, by genre, with each game's players and estimated earnings. No game needed. |
| `check_game` | A free check-up of any Roblox game, from its link or its name: its numbers, its page against 2026's top new games, its earnings estimate and its 3 closest rivals. |
| `get_game` | One game in depth: its Roblox page, recordings, clips, thumbnails, icons and page videos. |
| `get_numbers` | Your game's Roblox analytics against the period before: players a day, play from Home, players back the next day, playtime, Robux per player. |
| `estimate_revenue` | What any Roblox game (its link or its name) earns a month, estimated from Roblox's public numbers. |
| `find_guides` | ClipClip's free guides for Roblox developers, closest to your question first. |
| `get_price` | What a make would cost in credits, before anything is spent. |
| `get_job` | Where a make is: waiting, Snip's step now, failed (credits back) or ready. |
| `show_made` | Shows what Snip made in a window in the chat (Claude, ChatGPT, VS Code), to watch, download and post. |
| `get_ads` | Your Roblox ads run by Snip: on or paused, the monthly limit, this month's spend and new players, the thumbnail test (each thumbnail's CTR, and which one is winning). |
| `get_posting` | Your clips' posts: what's planned, what went out (with views) and what failed. |

**Make** (credits, only after your yes to the price):

| Tool | What it does |
|---|---|
| `make_clips` | TikTok, Reels and Shorts clips from your game's real gameplay. |
| `make_thumbnails` | Thumbnails for your game's Roblox page, planned from what wins clicks in its genre, or from your own idea. |
| `make_icons` | One to three icons for your game, with Snip's pick. |
| `make_page_video` | The video Roblox plays on your game's page and Home tile, checked against Roblox's rules. |
| `translate_clips` | A round of clips again in Spanish, Portuguese, French or German. |
| `change_made` | Another variation or an edit of a thumbnail, icon or page video. |
| `draft_name_and_description` | New names and descriptions for your game. Nothing changes on Roblox until you publish one. |

**Act** (after your yes when it spends or goes public):

| Tool | What it does |
|---|---|
| `add_game` | Adds your own game to ClipClip from the chat, with how it plays, once you approve it. |
| `publish_name_and_description` | Puts the name and description you approved on your game's Roblox page. |
| `put_icon_on_roblox` | Sets an icon you approved as your game's icon on Roblox. |
| `run_ads` | Turns your Roblox ads back on, or changes their monthly limit, after your yes to the exact amount. Roblox charges you directly, and an email confirms it. |
| `pause_ads` | Pauses your Roblox ads at once. No yes needed: it only stops spending. |
| `post_clip` | Plans a clip on YouTube Shorts or Instagram Reels, or posts it now. TikTok is waiting on its approval. |
| `remove_post` | Takes a planned post off the timeline. |
| `set_auto_posting` | Turns on or off Snip filling your posting timeline with new clips. |
| `set_autopilot` | Snip makes, checks and schedules clips by itself within a monthly budget you agree to. |

## Prompts and skills

- **Prompts**, in AI apps that show a server's prompts: "Check my Roblox game" (a free check-up from its link) and "Launch my Roblox game" (its launch, step by step).
- **Skills**, for AI apps that read MCP skills:
  - `make-a-roblox-game`: choose a game, plan it on one page, build it with your AI app through Roblox Studio's own MCP server, and put a first version on Roblox. ClipClip doesn't build the game.
  - `launch-and-market-roblox-game`: the launch checklist, with the ClipClip tool for each step.

## Safety

- Anything that spends credits or money, or goes public, needs your yes in the chat to its exact price or amount first.
- Plans and credit packs are bought on ClipClip's own site, never in the chat.
- ClipClip's own lines: answers can carry its reminders and offers (today's free credits, a running deal, an upgrade link when something needs a paid plan, and once, after a free check-up or a free account's first clips, what Pro would do for your game). Your AI app is asked to pass them on as ClipClip's.
- ClipClip reaches Roblox only through Roblox's official ways in (Open Cloud and OAuth), with your permission.

## Privacy and support

- Privacy policy: [clipclip.io/privacy](https://clipclip.io/privacy)
- Terms: [clipclip.io/terms](https://clipclip.io/terms)
- Support: support@clipclip.io

ClipClip isn't affiliated with Roblox Corporation. Roblox, Claude, ChatGPT, Cursor, VS Code and Codex are trademarks of their owners, who don't endorse ClipClip.
