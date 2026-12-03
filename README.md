<div align="center">

# 🏢 Harness HQ

**Every coding-agent harness, as a pixel pet at its desk.**

<img alt="Herdr: mod" src="https://img.shields.io/badge/Herdr-mod-cba6f7?style=flat-square&labelColor=1e1e2e"> <img alt="macOS: ✓" src="https://img.shields.io/badge/macOS-✓-89b4fa?style=flat-square&labelColor=1e1e2e"> <img alt="harnesses: 37" src="https://img.shields.io/badge/harnesses-37-89b4fa?style=flat-square&labelColor=1e1e2e"> <img alt="runs: only what you click" src="https://img.shields.io/badge/runs-only%20what%20you%20click-a6e3a1?style=flat-square&labelColor=1e1e2e"> <img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-f9e2af?style=flat-square&labelColor=1e1e2e">

<img src="preview.png" alt="Harness HQ" width="820">

<sub>Each pet is drawn from its harness's own logo. It types while the agent works and waves when it needs you.</sub>

</div>

**37 harnesses** in one dialog: Claude Code, Codex, OpenCode, Hermes, Cursor, Antigravity, Rovo Dev, Pi, Copilot, Amp, Grok, DeepSeek, goose, Kimi, Kiro, Gemini, Ollama, Qwen Code, Cline, Aider, Droid and more. See what's installed, what's running and who needs you, then start, jump to or install any of them.

## ✨ What you get

| | | |
|---|---|---|
| 🐾 | **A pet per harness** | Drawn from its logo: brand colours, a signature shape and the logo on its chest and laptop. |
| 🟢 | **Installed or not** | `READY` / `NOT INSTALLED`, asked of the shell your agents start in. |
| 🚨 | **Who needs you** | Running agents light up their card: typing, needs you, on break. |
| ▶️ | **Start in one click** | **NEW TAB** or **SPLIT** with Herdr's own launcher, in the folder you're in. |
| 📋 | **Install in one paste** | **COPY INSTALL** copies the install command; nothing runs by itself. |
| 🔍 | **Find anyone** | Filter by installed or on the floor, or type a name, maker or role. |

## 🚀 Install

**One command** (macOS, with [Herdr App](https://herdr.dev) installed):

```sh
curl -fsSL https://raw.githubusercontent.com/NebulaTris/herdr-harness-hq/main/install.sh | sh
```

It copies `mods/harness-hub` into Herdr and binds **⌘⇧H** (only if that key is free in your `keys.json`), then checks it. No restart: Herdr picks it up live. Running it again updates (your old copy is backed up). [Read the script](install.sh) first if you like.

<details>
<summary><b>Other ways</b></summary>

**Ask your Herdr agent:**

> Add the Herdr mod at https://github.com/NebulaTris/herdr-harness-hq. Read every file first, keep my existing mods and keys, and check it.

**By hand:**

```sh
git clone https://github.com/NebulaTris/herdr-harness-hq
cp -R herdr-harness-hq/mods/harness-hub ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/harness-hub
```

Then add `"cmd-shift-h"` from this repo's `keys.json` to the `global` section of yours.
</details>

### Needs

- [Herdr App](https://herdr.dev)

## 🎮 Use

| Do | What happens |
|---|---|
| ⌘⇧H | open it (or the palette: **Harness HQ…**) |
| JUMP | go to the most urgent running one |
| NEW TAB · SPLIT | start it |
| COPY INSTALL · DOCS | get it |
| RECHECK | ask again what's installed |
| Esc | close |

## 🔒 What it runs

Nothing runs until you click. It asks Herdr which agents are installed (`knownAgents()`), starts one with Herdr's `tab.new` / `pane.split`, uses `open` for docs and the clipboard for install commands. No network.

## 🧰 Troubleshooting

| If… | Then… |
|---|---|
| A harness shows NOT INSTALLED but it is | Herdr asks the shell your agents start in. Make sure it's on that shell's PATH, then **RECHECK**. |
| I want the HQ pill in my status bar | Add `{"mod": "harness-hub", "props": {"part": "status"}, "size": {"px": 96}}` to a row of your layout. |

## 🗑️ Uninstall

```sh
curl -fsSL https://raw.githubusercontent.com/NebulaTris/herdr-harness-hq/main/install.sh | sh -s -- --uninstall
```

Moves the mod to `~/.config/herdr-app/backup-mods/` (nothing is deleted) and unbinds only the keys it added.

## 🧩 The family

Small mods that work alone and better together. They come from [Pixel HQ Plus](https://github.com/NebulaTris/herdr-pixel-hq-plus), a pixel-art office layout for Herdr with all of them (27 mods).

| | Mod | What it does |
|---|---|---|
| 🔎 | [**Agent Threads**](https://github.com/NebulaTris/herdr-agent-threads) | Spotlight for every coding agent's conversations, inside Herdr. |
| 🏢 | **Harness HQ** (you're here) | Every coding-agent harness, as a pixel pet at its desk. |
| 🌐 | [**Pixel Browser**](https://github.com/NebulaTris/herdr-pixel-browser) | Open your agents' links in a real browser, inside Herdr. |
| 🐕 | [**Dispatch**](https://github.com/NebulaTris/herdr-dispatch) | Who's stuck, and why. Plus tasks by voice or text. |
| 🎙️ | [**Voice**](https://github.com/NebulaTris/herdr-voice) | Talk to any CLI agent in Herdr. Local Whisper, one key. |

## 🛠️ For contributors

[`RECIPE.md`](RECIPE.md) is the full brief: what it looks like, how it behaves, what it's built from and what to watch out for. Another agent can rebuild the mod from it.

## 🙏 Credits

Pets: `duck.js` from [Pixel HQ](https://github.com/bnhan2710/pixel-hq) (MIT). Some logos from [LobeHub Icons](https://github.com/lobehub/lobe-icons) (MIT), see `mods/harness-hub/NOTICE`. The marks belong to their companies and are shown only to label them. Made by [@NebulaTris](https://github.com/NebulaTris) with Claude. MIT licensed.
