# Mod Testing, Packaging, and Publishing to herdr.dev

## 1. Keep pure logic out of `main.js`

`herdr-app check` verifies initial syntax, module loading, and first render, not every edge case in file operations, conflict naming, base64 encoding, or viewport math.

Structure non-trivial mods in two layers:

- **`lib.js` / `paths.js` (pure JavaScript, zero `"herdr"` or `"gpui-*"` imports):** file classification, conflict naming, path safety checks, shell-script builders, base64/UTF-8 helpers, search ranking, and viewport math.
- **`main.js` (GPUI view layer):** thin wiring between `herdr` APIs, `gpui-kit` elements, and the pure helpers.

Add Node built-in tests (`node --test tests/*.test.mjs`, Node 18+) with zero external dependencies. Run them after every change:

```sh
node --test tests/*.test.mjs
```

## 2. Full verification checklist before shipping

Run all four checks before calling a mod or layout change done:

1. **Static and initial-render check:**
   ```sh
   herdr-app check ~/.config/herdr-app/mods/<name>
   ```
2. **Live runtime error check:**
   ```sh
   herdr-app status
   ```
   Confirm `"errors": []`. Also check for any `*.error` files inside `~/.config/herdr-app/`.
3. **Pure-logic unit tests:**
   ```sh
   node --test tests/*.test.mjs
   ```
4. **Visual verification:**
   ```sh
   herdr-app shot /tmp/herdr-verify.png
   ```
   Inspect `/tmp/herdr-verify.png` directly to confirm alignment, theme contrast, scrollbars, and overlays.

## 3. Handling `keys.json` cleanly

Never instruct users to overwrite their entire `~/.config/herdr-app/keys.json`. Ship only the mod's shortcut block in a standalone `keys.json` inside the mod repo (for example, `"mod:my-viewer": { ... }`) and document merging that section into `~/.config/herdr-app/keys.json`.

Remind users that editing `keys.json` gives them full ownership of keybindings, which means Herdr stops inserting new default shortcuts on future upgrades.

## 4. Publishing a layout or mod to herdr.dev

Recommended public repository layout:

```text
my-herdr-mod/
├── LICENSE          # Apache-2.0 (if derived from shipped Herdr mods) or MIT
├── NOTICE           # Attribution when cloned/derived from shipped mods
├── README.md        # Install commands, shortcuts, tests, and upgrade notes
├── RECIPE.md        # What it shows, how it behaves, how it is built, watch-outs, done-when
├── keys.json        # Optional mod-scoped shortcuts snippet
├── layouts/         # For layout repos (herdr-layout topic)
│   └── MyLayout.json
├── mods/            # Without generated *.d.ts files
│   └── my-mod/
│       ├── mod.json
│       ├── main.js
│       └── lib.js
└── tests/
    └── lib.test.mjs
```

Publishing guardrails:

- **GitHub topics:** tag layout repos with `herdr-layout` (for `herdr.dev/layouts`) and standalone mod repos with `herdr-mod` (for `herdr.dev/mods`).
- **Strip generated types:** exclude `gpui-kit.d.ts`, `herdr.d.ts`, and `gpui-base.d.ts` from `mods/<name>/` before copying into Git.
- **Sanitized previews only:** if adding `preview.png`, launch Herdr in a clean temporary workspace with sample folders and no client spaces, client names, or private conversations visible.
- **Keep personal workspace metadata out of public repos:** add private tracking files (`AGENTS.md`, `CLAUDE.md`, `STATUS.md`, `.env`) to `.gitignore` if the repo lives inside a personal workspace.
