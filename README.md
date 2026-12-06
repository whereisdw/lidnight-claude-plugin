# Lidnight plugin for Claude Code

Keep your MacBook awake while Claude Code works, even with the lid closed on battery, and let it sleep when the work is done.

This plugin adds three slash commands and one skill that drive the [Lidnight](https://lidnight.app/en/?from=claude-plugin) menu bar app. If Lidnight isn't installed, they fall back to plain `caffeinate` / `pmset` guidance (nothing is installed or changed without asking).

## Install

1. Install the companion Mac app (Apple Silicon, macOS 13+):

```bash
brew install whereisdw/tap/lidnight
```

*(Or download the Apple-notarized DMG at https://lidnight.app/en/?from=claude-plugin. Free with the lid open; closed-lid on battery is Pro with a 14-day or 5 closed-lid runs trial, no card, plus 100 early-access `$0` 1-Mac 1.x keys with code `EARLYFREE`.)*

2. Install this Claude Code plugin from a terminal (1-step CLI, Claude Code 2.1.292+):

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

## Why

When a Mac sleeps mid-response, Claude Code drops the partial reply and later rewrites the whole turn, often with no prompt cache, which burns usage limits. Closing the lid on battery is worse: macOS ignores `caffeinate`, and `pmset disablesleep` stays on until you remember to undo it. Lidnight watches your AI agents (Claude Code, Codex, Kiro, Gemini CLI, Antigravity) so the Mac stays awake only while work runs, restores normal sleep when it finishes, and optionally adds phone approval alerts and an away recap.

## See your limits too

`/lidnight:status` shows Lidnight's view when the app is installed. If you only want your Claude Code and Codex 5-hour and weekly limits in the menu bar, there's a free, open-source companion: [Lidnight Limits](https://github.com/whereisdw/lidnight-limits) (`brew install --cask whereisdw/tap/lidnight-limits`). It reads the official `/usage` and Codex's own session logs; nothing leaves your Mac.

For plain hook scripts without any app (answer `AskUserQuestion` from a hook, Stop notifications, ntfy phone push, caffeinate, leftover processes), see [claude-code-hooks-recipes](https://github.com/whereisdw/claude-code-hooks-recipes).

Disclosure: I build Lidnight. The plugin is MIT licensed and free; Lidnight has a free tier (lid open) and a one-time Pro (lid closed, even on battery).
