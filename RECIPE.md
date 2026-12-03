# Harness HQ

A dialog with every coding-agent harness Herdr knows, each a pixel pet at a desk, showing whether it's installed and running, with buttons to start, jump to, install or read about it.

![Harness HQ](preview.png)

This is the brief for building Harness HQ from an empty folder. The files in this repo are one build of it.

## What you see

- A 1072 × 720 dialog, no frame, Pixel HQ style: 2 px notched boxes with a 2 px offset shadow (`#11111b`), JetBrains Mono, bold upper-case labels, Catppuccin Mocha (`#1e1e2e` fill, `#45475a` frames).
- **Header**: two pets, **HARNESS HQ**, a mauve `37 ON STAFF` chip, "Every coding-agent harness Herdr knows, at its desk…". On the right, lamps for `N TYPING` (blue `#89b4fa`), `N NEED YOU` (pink `#f38ba8`), `N INSTALLED` (green `#a6e3a1`), and ×.
- **Filter row**: `ALL 37`, `INSTALLED n`, `ON THE FLOOR n` (the selected one framed mauve), a search box, `RECHECK`.
- **A grid of 4 cards per row**, scrolling. Each card:
  - the pet (about 90 px) at a desk with a coffee mug;
  - the harness icon and name, its role ("Staff Engineer", "Code Reviewer"), its maker;
  - a status line: `■ READY` (green), `■ NOT INSTALLED` (grey), `NO CLI HERE`, plus `N NEEDS YOU`, `N TYPING`, `N ON BREAK` when it's running;
  - `$ <command>`;
  - buttons: `JUMP` (pink, if running), `NEW TAB` (blue, if installed), `SPLIT`, `COPY INSTALL`, `DOCS`.

  A card whose agent needs you is framed pink with a `!`.
- **Footer**: `MORE` + buttons for the installed companions, and "⌘⇧H opens this · ESC closes".
- **Optional status pill** (`props.part = "status"`): a pet icon, `HQ`, `on-the-floor/installed`, and a pink lamp when one needs you.

## How it behaves

- **Pets**: they type while their agent is `working`, wave (angry, then scowling after 60 s) while `blocked`, celebrate when `done`, and have coffee when `idle`. Pets of harnesses that aren't installed are dimmed and still.
- **Order**: needs you first, then working, then on the floor, then installed, then the rest.
- **JUMP** goes to the most urgent running one (`agent.focus`). **NEW TAB** runs `tab.new {argv: run}` and **SPLIT** runs `pane.split {direction: "right", argv: run}`, in the focused space and folder. **COPY INSTALL** writes the install line to the clipboard. **DOCS** runs `open <url>`.
- Typing filters by name, maker and role. Esc closes. The installed list is shared (`harness-hub.known`) so the pill and dialog agree; it's rechecked every 2 min by the pill, or on RECHECK.

## Built from

- **`mod.json`**: `place: "none"`, overlay `{kind: "dialog", frame: "none", width: 1072, height: 720}`, a palette entry `mod.open {name: "harness-hub"}`. **`keys.json`**: `cmd-shift-h` → `mod.open:harness-hub`.
- **`main.js`**: a `View` with `InputState`/`Input`.
  - Herdr: `agents`, `knownAgents`, `focused`, `spaces`, `theme`, `run`, `props`, `closeOverlay`, `openOverlay`, `exec`, `checking`, `shared`, `setShared`, `nextCommand`, `window`, `appHome`.
  - Icons: `icons/<key>.svg` (Herdr's own) or `mods/harness-hub/logos/<key>.svg`.
- **`harnesses.js`**: each harness's key, name, maker, role, install line, docs URL, tint.
- **`duck.js` + `species-plus.js`**: pets built from rectangles in a 250 × 240 unit box. A species is a body colour plus a signature shape, the logo in pixels on the chest (`emblem`), and the logo on the laptop lid. `species-plus.js` is generated from the logos.

## Watch out

- `knownAgents()` can reject and is cached by Herdr for a minute. Keep the last answer.
- Some harnesses have no CLI (Cerebras, Antigravity as an app): show `NO CLI HERE`, not an install button.
- The dialog's `FocusHandle` must exist before `checking()` returns, or `herdr-app check` fails on `track_focus`.
- Small notched lamps (6 px) look like "+": draw them as plain squares.
- `MORE` must only offer mods that exist in `mods/`.

## Done when

- `herdr-app check` passes.
- ⌘⇧H opens it. Installed harnesses show READY, and NEW TAB starts one in a new tab.
- With a Claude Code agent blocked, its card is framed pink, its pet waves, and JUMP focuses it.
- Typing "google" leaves Gemini and Antigravity.
