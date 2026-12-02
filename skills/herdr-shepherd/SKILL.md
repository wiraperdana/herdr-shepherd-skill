---
name: herdr-shepherd
description: "Field-tested workflow for driving Herdr (`herdr-app` and `hc` / `herdr-core`), customizing layouts and keybindings, building and debugging GPUI mods, unit-testing pure mod logic with Node, and shipping clean layouts or mods to herdr.dev. Use whenever the user works with Herdr, herdr-app, herdr-core, hc, Herdr layouts, or Herdr GPUI mods across any agent harness."
---

# /herdr-shepherd

A practical field manual for working safely and productively with [Herdr](https://herdr.dev) across any coding-agent harness (Claude Code, Codex, Antigravity CLI, or other Agent Skills compatible tools).

Herdr ships its own live reference files on every startup. This skill sits on top of them: it teaches the exact division of responsibilities, the edit-check-verify loop, hard-won GPUI/QuickJS pitfalls, and the unit-testing and publishing discipline that keep mods reliable.

## Reference files, load on demand

| File | Load when |
|---|---|
| `references/gpui-gotchas.md` | Building, fixing, or reviewing any Herdr GPUI mod (`main.js`, scrolling, zoom, drag-and-drop, popups, remote `exec`, or QuickJS runtime limits) |
| `references/mod-testing-and-release.md` | Separating pure logic into `lib.js`, running `node --test`, packaging `keys.json`, or publishing a layout or mod to `herdr.dev` |

## 1. Two binaries, one mental model

Herdr splits UI orchestration from terminal lifecycle:

- **`herdr-app`** controls the desktop GPUI window: spaces, tabs, panes, layouts, mods, overlays, hot-reload, validation (`herdr-app check`), live diagnostics (`herdr-app status`), and internal frame capture (`herdr-app shot`).
- **`hc` (`herdr-core`)** runs persistent terminals and agents that survive window closes and updates, plus remote machines (`hc ls`, `hc run`, `hc send`, `hc read`, `hc wait`, `hc exec`, `hc file`, `hc machine ls`).

Use `herdr-app` when changing what the user sees on screen. Use `hc` when starting, reading, steering, waiting on, or orchestrating background programs, helper agents, or remote commands. Run `herdr-app --skill`, `herdr-app commands`, or `hc --skill` to verify exact flags and schemas for the installed version.

## 2. Configuration home (`~/.config/herdr-app/`)

Herdr reads its entire interface from `$HERDR_APP_HOME` (default `~/.config/herdr-app/`) and hot-reloads edits immediately.

| Path | Role | Editable |
|---|---|---|
| `AGENTS.md`, `herdr.d.ts`, `gpui-kit.d.ts` | Installed API guide and exact TypeScript definitions for the running Herdr version | Read only (rewritten every start) |
| `AGENTS.local.md` | Optional machine-specific notes written by the user | User-owned (never overwritten by Herdr) |
| `layouts/<name>.json` | Window layout tree, pane frames, padding, theme, and mod placement | Editable for personal layouts |
| `mods/<name>/` | GPUI JavaScript views (`main.js`), link handlers (`link.js`), and manifest (`mod.json`) | Editable for personal mods |
| `keys.json` | Global, terminal, and mod-scoped keyboard shortcuts | Editable (once edited, Herdr stops adding new default bindings on upgrade) |
| `settings.json` | Zoom, sounds, ligatures, terminal metrics, scroll speed, worktrees directory | Editable |
| `frame/`, `icons/` | Shipped app screens and program icons | Read only (rewritten every start) |
| `view.json`, `shared.json`, `window.json`, `data/` | Runtime state and mod persistence | Managed by Herdr |

Always check whether `$HERDR_APP_HOME/AGENTS.local.md` exists before editing. It holds the user's own layout choices, custom mods, and repository sync rules.

## 3. Mandatory workflow for every Herdr change

Follow this loop in order on every layout, keybinding, or mod task:

1. **Inspect live state first.** Read `$HERDR_APP_HOME/AGENTS.local.md` (if present), check relevant signatures in `herdr.d.ts` or `gpui-kit.d.ts`, and run `herdr-app status` (plus `herdr-app ls` if acting on spaces, tabs, or panes).
2. **Never edit shipped assets in place.** Clone shipped layouts with `layout.clone` and shipped mods with `mod.clone` before modifying structure or code.
3. **Edit the live source of truth in `$HERDR_APP_HOME/`.** Herdr hot-reloads valid saves immediately and writes parse or runtime failures to `<name>.error` and `herdr-app status`. A screen that still looks fine can mean Herdr kept the previous working version; never assume a save succeeded without checking.
4. **Validate every mod edit:**
   ```sh
   herdr-app check ~/.config/herdr-app/mods/<name>
   herdr-app status
   ```
   Confirm `check` exits with code 0 and `status` reports `"errors": []`.
5. **Verify visuals when UI changed.** Capture an internal frame with `herdr-app shot /tmp/herdr-check.png` and inspect the rendered image directly before claiming visual correctness. Avoid switching the user's active space or closing their tabs without permission.
6. **Run pure-logic tests and sync to version control.** If the mod has a source repository, copy changed files there (never copy Herdr's generated `.d.ts` files into a mod repo) and run its `node --test` suite before committing.

## 4. Hard safety and privacy rules

- **Never publish raw `herdr-app shot` images.** Live window frames expose real space names, client repositories, file paths, and agent conversations. Use a clean, sanitized window when making public previews.
- **Never stop or restart `herdr-app` or `hc server` unless asked.** Stopping core disrupts every running terminal across all spaces.
- **Do not launch bare `herdr-app` to inspect state.** Bare `herdr-app` opens or raises the window; use `herdr-app status`, `herdr-app ls`, or `herdr-app commands`.
- **Use `hc wait` instead of sleep loops.** Run one `hc wait` per tool call and inspect the output before starting another wait.
- **Remember the built-in escape hatch.** `ctrl-alt-shift-escape` always resets the active layout and `keys.json` aside to the default `main` layout; nothing can rebind it.

## 5. Multi-harness and sandbox tips

- **Sandboxed CLIs (such as Antigravity CLI):** `~/.config/herdr-app/` and `~/.local/bin/hc` usually live outside a project repository root. Launch dedicated Herdr sessions with `agy --add-dir ~/.config/herdr-app`, or request approval only for the specific `herdr-app` and `hc` commands that require access outside the workspace.
- **Keep pure logic testable inside the workspace sandbox:** Putting file classification, path helpers, viewport math, and shell-script builders in `lib.js` or `ops.js` (with zero `"herdr"` imports) lets any harness run `node --test` quickly inside a standard sandbox.
