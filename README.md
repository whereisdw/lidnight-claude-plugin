# Lidnight plugin for Claude Code

```bash
brew install whereisdw/tap/lidnight
```

Keep your MacBook awake while AI coding agents work, even with the lid closed on battery, and let it sleep when the work finishes.

### Why Pro is worth paying for

- **Keep agents running with the lid closed (even on battery):** stays awake while Claude Code, Codex, Kiro, Gemini CLI, or Antigravity run, sleeps 10 minutes after tasks finish, and cuts off at 10% battery or 45°C.
- **Session status, limits, and phone approvals in one place:** see every active or waiting session and your 5-hour/weekly usage limits in the menu bar, approve or reply from your phone over AES-GCM (`/remote/`), and read a recap when you open the lid.
- **Mac resources and thermal control alongside your runs:** watch CPU, memory, battery temperature, and network activity from the same menu bar app, with per-temperature SMC fan control.

**Pricing & trial (Apple Silicon, macOS 13+, Apple-notarized):** Open-lid monitoring and limit tracking are **free** (no admin password, no account). **Pro** is a one-time payment of **$9.99** (1 Mac) or **$14.99** (3 Macs, $5.00/Mac) with 1.x updates and a **14-day full refund**. Every download includes a **14 days or 5 closed-lid runs (10+ min)** Pro trial, no payment card required.

- Download DMG & details: https://lidnight.app/en/?from=claude-plugin
- Pro pricing & 3-Mac pack: https://lidnight.app/en/buy/?from=claude-plugin

---

## Install this Claude Code plugin

This plugin is **macOS-only** (Apple Silicon, macOS 13+, Claude Code CLI / Desktop). It adds three slash commands and one skill that drive the optional Lidnight menu bar app. If Lidnight isn't installed, they fall back to plain `caffeinate` / `pmset` guidance (nothing is installed or changed without asking).

From a terminal (1-step CLI, Claude Code 2.1.292+):

```bash
claude plugin install lidnight --marketplace whereisdw/lidnight-claude-plugin
```

Or inside Claude Code (2-step):

```text
/plugin marketplace add whereisdw/lidnight-claude-plugin
/plugin install lidnight@lidnight
```

## Commands

| Command | What it does |
|---|---|
| `/lidnight:awake [auto\|timer N\|until\|keep]` | Start keeping the Mac awake. `auto` (default) stays awake while AI agents work and sleeps ~10 minutes after they go quiet |
| `/lidnight:status` | Is the Mac being kept awake? Runs `lidnight doctor` when something looks off |
| `/lidnight:sleep` | Stop keeping it awake now |

The `keep-awake` skill kicks in when you mention leaving a long task running, closing the lid, or "Your computer went to sleep mid-response".

## What it runs

Everything happens locally, only when you use a command or the skill applies:

- `lidnight start | stop | status | doctor`: the Lidnight app's own CLI (installed from the app's settings)
- `open -g "lidnight://..."`: the app's URL scheme, used when the CLI isn't on your PATH
- `pmset -g` / `pmset -g assertions`: read-only checks of the current sleep state when Lidnight isn't installed

The plugin has no hooks, no MCP servers and no network calls of its own, and it never runs `sudo` or changes power settings without asking you first.

## See your limits too

`/lidnight:status` shows Lidnight's view when the app is installed. If you only want your Claude Code and Codex 5-hour and weekly limits in the menu bar, there's a free, open-source companion: [Lidnight Limits](https://github.com/whereisdw/lidnight-limits) (`brew install --cask whereisdw/tap/lidnight-limits`). It reads the official `/usage` and Codex's own session logs; nothing leaves your Mac.

For plain hook scripts without any app (answer `AskUserQuestion` from a hook, Stop notifications, ntfy phone push, caffeinate, leftover processes), see [claude-code-hooks-recipes](https://github.com/whereisdw/claude-code-hooks-recipes).

Support & policies: `support@dawonlabs.com` · [Security](https://lidnight.app/en/security/) · [Privacy Policy](https://dawonlabs.com/en/privacy/)

Disclosure: I build Lidnight. The plugin is MIT licensed and free; Lidnight has a free tier (lid open) and a one-time Pro license ($9.99 for 1 Mac / $14.99 for 3 Macs).
