# Lidnight plugin for Claude Code

Claude Code's built-in Keep awake stops idle sleep while a turn runs, but closing your MacBook lid still pauses the session until morning. This MIT plugin adds `/lidnight:awake`, `/lidnight:status`, and `/lidnight:sleep` so you can control Lidnight (Apple Silicon, macOS 13+) directly from Claude Code.

```bash
brew install whereisdw/tap/lidnight
claude plugin install lidnight --marketplace whereisdw/lidnight-claude-plugin
```

### Catches the three moments overnight runs stop

- **Closing the lid (even on battery):** stays awake while Claude Code, Codex, Kiro, Gemini CLI, or Antigravity run, sleeps 10 minutes after tasks finish, and cuts off at 10% battery or 45 °C (42 °C warning).
- **Approval waits:** flags every waiting session in the menu bar and lets you approve or reply from your phone over AES-GCM (`/remote/`, Pro; `rm -rf`, `git push`, and `sudo` stay Mac-only).
- **Limit stops and temporary service errors (Pro, opt-in):** continues stopped Claude Code or Codex sessions once per 5-hour or weekly limit reset (logged to `ResumeLedger`, with a Mac and phone alert if sending fails), and retries temporary Claude Code server or overload errors up to 3 times (1 / 5 / 15 min) over the session socket.

**Also in the same menu bar app:** live session status, 5-hour/weekly usage limits, a wake-up recap, and Mac CPU, memory, battery temperature, network, and temperature-based SMC fan control.

**Free vs. Pro, trial & pricing (Apple Silicon, macOS 13+; Intel Macs are not supported; closed-source, Apple-notarized DMG):** Open-lid keep-awake, session monitoring, and limit tracking are **free** (no admin password, no account). **Pro** adds closed-lid battery mode, phone alerts/approvals, opt-in limit-reset auto-resume, opt-in Claude Code error auto-retry, and SMC fan control (asks for an admin password once to install a removable privileged helper). Pro is a one-time license of **$9.99** (1 Mac) or **$14.99** (3 Macs, $5.00/Mac) with 1.x updates and a **14-day full refund**. Every download includes a **14 days or 5 closed-lid runs (10+ min)** Pro trial, no payment card required.

- Download DMG & details: https://lidnight.app/en/?from=claude-plugin
- Pro pricing & 3-Mac pack: https://lidnight.app/en/buy/?from=claude-plugin

## Inside Lidnight v1.11.90

| Overnight blocker | What Lidnight does | Visual proof |
| :--- | :--- | :--- |
| Lid closed on battery | Keeps agents awake; auto-sleeps 10 min after finish; 10% battery & 42°C/45°C thermal guard | [Card 1](./assets/card-1-lid-closed.png) |
| Stuck on permission prompt | Flags menu bar/notch; approve over AES-GCM mobile browser `/remote/` (`rm -rf`/`git push`/`sudo` Mac-only) | [Card 2](./assets/card-2-approval-remote.png) |
| Rate limit or 5xx overload | Opt-in once-per-reset auto-resume + failure phone alert; opt-in Claude Code temporary service error auto-retry | [Card 3](./assets/card-3-limit-resume-retry.png) |

![Lidnight v1.11.90 closed-lid awake menu bar and Power & protection settings](./assets/card-1-lid-closed.png)
![Lidnight v1.11.90 menu bar approval card and encrypted mobile /remote/ screen](./assets/card-2-approval-remote.png)
![Lidnight v1.11.90 Settings AI setup Behavior panel for limit-reset resume and service error retry](./assets/card-3-limit-resume-retry.png)

- Full app details & download: [lidnight.app](https://lidnight.app/en/?from=claude-plugin)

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

Support & policies: `support@dawonlabs.com` · [Security](https://lidnight.app/en/security/?from=claude-plugin) · [Privacy Policy](https://dawonlabs.com/en/privacy/)

Disclosure: I build Lidnight. The plugin is MIT licensed and free; Lidnight has a free tier (lid open) and a one-time Pro license ($9.99 for 1 Mac / $14.99 for 3 Macs).
