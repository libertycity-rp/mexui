# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`mexui` is a client-side GUI library packaged as a **GTA:Connected resource**. There is no build system, no test suite, no package manager, and no lint config — the source files are pure JavaScript loaded directly by the GTA:Connected runtime in the order declared in `meta.xml`. "Running" the project means dropping the resource folder into a GTA:Connected server and starting it; iteration is done in-game.

The runtime is *not* a browser or Node — it exposes globals such as `gta`, `graphics`, `gui`, `lucasFont`, `Vec2`, `Vec3`, `toColour`, `addEventHandler`, `removeEventHandler`, `setInterval`/`setTimeout`/`clearTimeout`, `console`, `openFile`, `localPlayer`, `localClient`, the `GAME_GTA_*` constants, `SDLK_*` keycodes, and `KMOD_*` modifier flags. Don't reach for `document`, `window`, `fetch`, `require`, `import`, `module`, ES classes, etc. — none of them exist here. Stick to the prototype + `mexui.util.extend` pattern used throughout the codebase.

## Repository layout

- `meta.xml` — the resource manifest. **Every script must be listed here in dependency order.** When you add a new file under `mexui/Core/...`, you must also add a `<script>` entry, and place it after anything it inherits from or references at load time (default styles depend on parent default styles existing).
- `mexui/mexui.js` — top-level namespace, global event wiring, focus/hover state, render loop entry, public `mexui.window(...)` / `mexui.removeWindow(...)` / `mexui.setInput(...)` API.
- `mexui/Core/Native.js` — thin wrapper over the runtime's `graphics`/`lucasFont` APIs (`drawRectangle`, `drawText`, `drawAALine`, `loadImage`, font cache). All rendering should go through `mexui.native.*` rather than calling `graphics.*` directly so colour/border/transition handling stays consistent.
- `mexui/Core/Utility.js` — `mexui.util.*` helpers: `extend`, geometry/hit-testing, style cascade plumbing (`linkStyles`, `linkGlobalStyles`, `linkBaseControlStyles`, `mergeStyles`, `getTransitionStyles`, `interpolateStyle`), input character classifiers, date/year helpers.
- `mexui/Core/Init.js` — single line: `mexui.init();`. Must be the **last** script in `meta.xml`.
- `mexui/Core/Entity/` — base prototypes (`StyleableEntity`, `Component`, `Transition`, `ControlAxis`, `ControlWithEntries`).
- `mexui/Core/Component/` — top-level component types (`Window`, `Control`, `Entry`, `Event`).
- `mexui/Core/Control/` — concrete controls (Button, TextInput, List, Grid, DropDown, Tree, TabPanel, Menu, etc., plus the validating text-input subclasses Integer/Number/Letter/Date/Time/Year/...).
- `mexui/Core/Entry/` — row/cell/tab/item types belonging to entry-bearing controls (ListRow, GridRow/Column, TreeRow, DropDownItem, Tab, MenuItem).
- `mexui/Images/` — PNG assets loaded via `mexui.native.loadImage` and registered in `mexui.images` (e.g. `downArrow`).

## Architecture

### Inheritance chain

Done via prototype manipulation in `mexui.util.extend(derived, base)` (note: `constructor` is set to the *base*, not the derived class — this is intentional and existing code relies on it). Constructors chain by calling base constructors as plain functions on `this`:

```
StyleableEntity                  // styles, shown, hover/focus, transitions
   └── Entity.Component          // moveable, isCursorOverComponent
        ├── Component.Window     // top-level container, owns controls[], titleBar
        └── Component.Control    // belongs to a window, has position/size/callback, bindTo
             ├── Component.Entry      // (extends Control) axis-aware row/item belonging to a control
             ├── Entity.ControlWithEntries  // adds axis.x/axis.y + scrollBars
             └── concrete Control.*  // Button, TextInput, Image, ...
```

Multi-base composition is done by calling several base constructors in sequence (see `Control/List.js`: it calls both `Component.Control` and `Entity.ControlWithEntries`). When you do this, only the first base appears in the prototype chain via `extend` — the second one's methods are inherited explicitly inside `triggerEvent`/`renderAfter` overrides.

### Registering a new control

Use the helpers in `Utility.js` rather than wiring prototypes by hand:

```js
mexui.util.createControlConstructor('MyControl', /* hasEntries */ false, function(window, x, y, w, h, text, styles, callback) {
    mexui.Component.Control.call(this, window, x, y, w, h, this.linkControlStyles('MyControl', styles), callback);
    this.text = text;
});

mexui.util.linkBaseControlStyles('MyControl', { /* per-part default styles */ });

mexui.Control.MyControl.prototype.render = function() { /* ... */ };
```

Then expose it on `Window` by adding a one-liner factory at the bottom of `Core/Component/Window.js` (e.g. `Window.prototype.myControl = function(...) { return this.addControl(new mexui.Control.MyControl(this, ...)); };`) and add the `<script>` line to `meta.xml`. Validating text-input variants (`Integer`, `Number`, `Date`, `Year`, ...) follow a different pattern — they extend `Control.TextInput` and define `validateInputCallback` (per-character) and/or `validateValueCallback` (full text); see `Core/Control/Integer.js` for the canonical shape.

### Event flow

Real input arrives through `addEventHandler` listeners set up in `mexui.bindEvents` (`mexui/mexui.js`). Each listener calls `mexui.triggerEvent(name, data)`, which:

1. Iterates `mexui.windows` in **reverse z-order** (top window first).
2. Skips hidden windows. For each visible window it calls `window[name](e, data)`, then the inherited `Entity.Component.prototype[name]` (or vice versa if `callBaseMethodFirst`).
3. Stops as soon as `e.used` becomes truthy.

`Component.Window.prototype.triggerEvent` then fans the same event out to its `controls[]`, with the same `e.used` short-circuit. Controls set `e.used = true` when they consume an event; mouse-down on a control also sets `e.clickedAControl = true` so `mexui.focusedControl` is updated correctly. `ControlWithEntries.prototype.triggerEvent` first routes events to its scrollbars before falling through to the underlying control.

Render is similarly driven from a runtime event: `mexui.render` is bound to `onDrawnHUD` on GTA:SA and `onBeforeDrawHUD` elsewhere, and runs `render()` then `renderAfter()` on every shown window each frame.

### Style cascade

Styles are plain objects nested by **control part name** (`main`, `title`, `icon`, `caret`, `placeholder`, `row`, `focused`, `invalidValue`, ...). Each part has a `hover` and optional `focus` sub-object that overlay the part's base styles. Cascade is implemented by `__proto__` chains, not by deep-copy:

- `mexui.util.linkGlobalStyles` points each part's `__proto__` at `globalDefaultStyles.all` so common things like `textFont`, `textSize`, `textColour`, `lineWeight` always resolve.
- `mexui.util.linkStyles` then chains user-provided styles' `__proto__` at the control's defaults so user overrides win, defaults fall through.
- At render time, `StyleableEntity.prototype.getStyles(part)` returns the part's styles — merged with `hover` if hovered, or interpolated between `main` and `hover` if a `Transition` is processing for that part.
- Hover transitions kick in automatically when the part's `hover` object has `transitionTime` / `transitionDelay`. The `Entity.Transition` state machine in `Core/Entity/Transition.js` drives them.

Because of the `__proto__` linking, **never `JSON.parse(JSON.stringify(styles))`** — you'll lose the chain. Use `mexui.util.mergeStyles` / `getTransitionStyles` if you need a flat snapshot. Both `backgroundColour`/`backgroundColor` (and the rest of the British/American pairs) are accepted everywhere; preserve that when reading style values (`styles.borderColour || styles.borderColor`). Sentinel value `'none'` disables a colour.

### Entries, axes, and scroll bars

Controls that hold variable-length data (`List`, `Grid`, `Tree`, `TabPanel`, `DropDown`, `Menu`) call `mexui.Entity.ControlWithEntries.call(this, ...)` after the base `Component.Control.call`. That sets up `this.axis.x` and `this.axis.y` (`Entity/ControlAxis.js`), each of which owns its own `entries[]` and a `ScrollBar` instance. Adding/removing entries should go through `axis.addEntry` / `removeAllEntries` so `checkToShowScrollBar` runs. Scroll-aware screen positioning is handled in `Component.Control.prototype.getScreenPosition` via `boundTo` + the axis's `getScrolledOffsetFixedStart`.

### Key invariants and gotchas

- `mexui.windows` is the z-order — last element is on top. `Window.setTop()` re-splices to the end.
- `mexui.focusedControl` and `mexui.hoveredComponent` are global singletons. Tab cycles focus across all windows via `cycleFocusedControl`.
- Coordinates: positions are screen-space `Vec2`. Negative `size.x`/`size.y` are normalised inside `mexui.native.draw*` rather than at the call site. `Window` constructor accepts `x === -1` / `y === -1` to mean "centre on screen", and `w/h <= 0` to mean default 500x250.
- Default font is created lazily and cached in `mexui.fonts[size][font]` via `mexui.native.getFont`.
- `mexui.setInput(true)` shows the cursor and (on non-IV games) freezes the camera at its current look-at; `false` restores it. Always pair them.
- Image filenames in `meta.xml` are relative to the resource root (`mexui/Images/...`) and must be declared as `<file type="client" .../>` in addition to any `mexui.native.loadImage` call.

## Working in this repo

- **Adding a script:** create the file under `mexui/Core/...`, then add the `<script language="javascript" type="client" src="..."/>` entry to `meta.xml` *before* `Init.js` and *after* anything it depends on. Forgetting to register the file is the single most common mistake.
- **No build / lint / test commands exist.** Verification means loading the resource in GTA:Connected and exercising the UI; document any in-game test paths in the PR rather than inventing fake commands.
- **Style:** the codebase uses tabs for indentation, `var`-heavy older JS with occasional `let`/`const`/arrow functions. Match the surrounding file's style rather than modernising drive-by.
- **README.md** is a user-facing API cheat sheet for the public `window.*` factories. If you add or rename a public factory in `Component/Window.js`, update the README list to match.
