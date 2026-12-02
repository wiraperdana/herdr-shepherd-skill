# herdr-shepherd

An agent skill (`/herdr-shepherd`) for working safely and productively with [Herdr](https://herdr.dev) across Claude Code, Codex, Antigravity CLI, and other Agent Skills compatible harnesses.

Herdr already ships its own CLI reference (`herdr-app --skill`, `hc --skill`) and generated API guide (`~/.config/herdr-app/AGENTS.md`). `herdr-shepherd` complements those docs with the field-tested playbook that prevents repeated trial-and-error:

- Clear division of duties between `herdr-app` (window, spaces, tabs, panes, layouts, mods) and `hc` / `herdr-core` (persistent terminals, background helper agents, remote machines).
- Mandatory edit, validate, and verify loop (`clone` shipped assets, edit live in `~/.config/herdr-app/`, run `herdr-app check`, confirm `herdr-app status` has zero errors, inspect `herdr-app shot`, and sync cleanly back to Git).
- Hard-won GPUI and QuickJS gotchas distilled from building real Herdr mods: why single-container `overflow_scrollbar()` stops resizing dynamically, two-scroller and custom 2D viewport patterns, zoom coordinate scaling, `props()` vs `init` arguments, why custom actions must never be named `close()`, popup async lifetimes, and chunked SHA-256 remote file writes.
- Pure-logic `lib.js` separation with built-in `node --test` unit testing so mod behavior can be verified before touching the live window.
- Privacy and safety guardrails (never publish raw `herdr-app shot` frames, never stop `hc server`, escape hatch `ctrl-alt-shift-escape`) plus sandbox tips for harnesses like Antigravity CLI (`agy --add-dir ~/.config/herdr-app`).

## When to use it

For simple one-off window commands (opening a tab or switching a theme), Herdr's built-in `herdr-app --skill` is already enough. Install `herdr-shepherd` when you build or customize GPUI mods, maintain personal layouts, work across multiple agent harnesses, or publish packages to `herdr.dev/layouts` and `herdr.dev/mods`.

## Install

Clone the repository and run the installer:

```sh
git clone https://github.com/wiraperdana/herdr-shepherd-skill.git
cd herdr-shepherd-skill
./install.sh
```

`install.sh` symlinks `skills/herdr-shepherd` into:

- `~/.claude/skills/herdr-shepherd` (Claude Code)
- `~/.agents/skills/herdr-shepherd` (Codex and universal Agent Skills hosts)
- `~/.gemini/antigravity-cli/skills/herdr-shepherd` (Antigravity CLI, when `~/.gemini/antigravity-cli` exists)

If you manage skills with [Skillshare](https://github.com/runkids/skillshare), link `skills/herdr-shepherd` into your Skillshare global source directory and run `skillshare sync -g`.

## Machine-specific notes

Keep personal layout paths, custom mod inventories, and local repo locations in `~/.config/herdr-app/AGENTS.local.md`. Herdr preserves that file across restarts and updates, and `/herdr-shepherd` always reads it before making edits.

## Structure

```text
skills/herdr-shepherd/
├── SKILL.md
└── references/
    ├── gpui-gotchas.md
    └── mod-testing-and-release.md
```

## License

MIT. See [LICENSE](LICENSE).
