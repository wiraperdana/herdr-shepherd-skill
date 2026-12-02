# GPUI and QuickJS Field Gotchas for Herdr Mods

These patterns come from real bugs encountered while building and shipping multi-feature Herdr mods (`file-explorer` and `file-viewer`). Check this list before writing interactive GPUI views.

## 1. Runtime environment limits (QuickJS, not Node or Browser)

Herdr mods run in an embedded QuickJS engine driving Rust GPUI elements.

- **No DOM, HTML, CSS, or WebView.** Every element is built with `gpui-kit` (`div`, `svg`, `image`) and `gpui-base` (`v_flex`, `h_flex`, `Editor`, `Input`, `TextView`, `Scrollbar`).
- **No Node APIs and no `setTimeout`.** Use `cx.timer.every(ms, fn)` or `await cx.sleep(ms)` inside `cx.spawn(async cx => ...)`.
- **No `TextEncoder`, `Buffer`, or `btoa`.** If a mod needs UTF-8 byte encoding or base64 (for example, hashing or remote file upload), write pure JS helpers in `lib.js` and test them in Node with `TextEncoder` stubbed to `undefined`.

## 2. Scrolling and dynamic content sizing

- **Avoid a single `overflow_scrollbar()` on dynamically resizing content.** A single two-axis `overflow_scrollbar()` container can fail to update its scroll extents when a child grows dynamically (such as expanding folders in a tree or zooming an image).
- **For scrollable lists or trees that also need horizontal scrolling:** pair two dedicated scrollers. Put `overflow_x_scroll()` on the outer `h_flex`, put `overflow_y_scrollbar()` on the inner `v_flex`, and give the inner vertical scroller an explicit `.w(computedWidth)` alongside `.min_w_full()` and `.h_full()`. A vertical scroller does not automatically expand to match its widest child.
- **For zoomable 2D canvases (such as image viewers):** build an explicit 2D viewport with `relative().overflow_hidden()`, `on_size_change`, `on_scroll_wheel`, `on_pinch`, and `on_mouse_down` / `on_window_mouse_move` / `on_window_mouse_up` for drag-to-pan. Position the content via `absolute().left(x).top(y)` and render viewport-pinned scrollbar thumbs directly inside the `relative()` container.
- **Always normalize `-0`.** Clamping with `Math.max(-0, val)` produces `-0`, which breaks strict equality assertions in tests; append `|| 0`.

## 3. Coordinates, zoom, and pointer events

- **Divide window pixels by `settings().zoom`.** Event coordinates (`event.position`, `event.local_position`, `event.delta`) and `on_size_change` dimensions arrive in window pixels. Divide them by `settings().zoom || 1` before mixing them with GPUI script lengths (`.w()`, `.h()`, `.left()`, `.top()`, or `ScrollHandle.offset()`).
- **Support mouse wheels without horizontal scroll.** In custom `on_scroll_wheel` handlers, map `Shift + vertical wheel` (`e.modifiers?.shift && dx === 0 && dy !== 0`) to horizontal movement.
- **Handle drags that leave the element.** Attach `on_window_mouse_move` and `on_window_mouse_up` to a plain layout element (`div`, `h_flex`, `v_flex`). Always check `!e.pressed_button` inside `on_window_mouse_move` to cancel the drag cleanly if the mouse button was released outside the window.

## 4. Mod lifecycle, props, and identity

- **Read props with `props()` from `"herdr"`.** The `_props` argument passed to `init(_props, cx)` stays empty for mods opened via `tab.new`.
- **Never name a custom action `close()`.** Herdr calls `View.close(cx)` automatically when a tab or view closes. Calling `run("tab.close")` inside `close()` closes the next tab too, and on the last tab prompts to close the entire space. Use `dismiss()` or `askClose()` for your own close commands, and keep `close()` strictly for fast cleanup (such as saving a draft within the 250 ms budget).
- **Never retain `cx` across callbacks.** Each event handler, timer callback, and spawned task receives its own `cx`.
- **Guard side effects during `herdr-app check`.** Import `checking` from `"herdr"` and return early (`if (checking()) return;`) before spawning background tasks or external processes in `init()`.
- **Give stateful elements stable `.id(...)` names.** Elements without an `.id()` lose press, focus, or scroll state whenever a conditional sibling appears above them.

## 5. Popups, overlays, and drag-and-drop

- **Finish slow work before closing a popup.** Calling `closeOverlay(...)` terminates that popup mod instance and cancels pending async tasks inside it. For slow operations (copy, paste, duplicate, delete), show a busy state, await completion, and close the popup afterward.
- **Place `.drag_paths(...)` on the element that holds `.id()`.** Placing it on a child restricts drag initiation to that child only. Keep `.drag_paths(...)` before `.on_click(...)` so plain clicks still work.
- **`on_drop` only fires for drags from outside the app (such as Finder).** In-app drag-to-move between rows requires pointer event tracking (`on_mouse_down`, `on_mouse_move`, `on_mouse_up`) while temporarily suppressing `.drag_paths(...)` (for example, while `Option` is held).

## 6. Files, images, and remote machines

- **Classify binaries before calling `readTextFile`.** `readTextFile` throws on invalid UTF-8 bytes; check the extension first and read only text groups.
- **Images must live inside `$HERDR_APP_HOME`.** `image(relPath)` loads paths relative to the app home directory and needs explicit `.w()` and `.h()`. Symlink local images into `<appHome>/data/<mod>/images/<hash>.<ext>` and read dimensions with `sips` (macOS) or an equivalent tool.
- **Safe remote writes over `exec(..., { on })`:** Linux caps single command arguments around 128 KB. Chunk base64 payloads into 64 KB pieces (multiples of 4 characters), pass paths and chunks only via positional arguments (`$1`, `$2`, never interpolated into shell text), compare SHA-256 against the opened snapshot before replacing, resolve symlinks with `readlink -f`, preserve file mode bits, and atomically `mv -f` from a sibling temp file.
