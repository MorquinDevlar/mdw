# Changelog

Entries go under `## Unreleased` as the work lands, in the same commit as the
change, so nothing has to be reconstructed from the git log later. Entries are
user-facing only: what game-package authors and players will notice.
Development tooling, tests, and Claude Code commands are not listed.
`tools/release.sh X.Y.Z` promotes that section to a dated `## X.Y.Z` heading,
leaves a fresh empty `## Unreleased` behind, and uses the promoted body
verbatim as the GitHub release notes.

## Unreleased

## 0.11.0 - 2026-12-08

### Added
- `mdw.setHeaderStatus({ left, center, right })` puts a game's own text in
  the header bar: `left` after the last menu button, `center` on the middle
  of the window, `right` flush right. Each part is one line of decho text,
  and `nil` clears them. MDW hides a part that does not fit, the centre
  first, then the left, then the right, and never lets the text reach a
  button. `mdw.headerStatusColumns()` gives the columns open for the text,
  so a game can drop pieces of its own before MDW hides a whole part. New
  `headerStatusGap` (default 16 px) is the least space around each part.
- `mdw.createBar` takes `lines = n` for a bar that is n rows of the content
  font tall and follows a font change. `mdw.barHeightForLines(n)` gives that
  height, and new `barTextPadding` (default 3 px) is the space above and
  below the rows.

### Changed
- Sidebars, Widgets, Font Size and Theme are rows in the gear's dropdown
  and no longer buttons in the header bar. A click on one opens its menu
  beside the dropdown, level with its row, and the dropdown stays open. The
  header bar is now the gear, then a game's own menus, then the status text.
- `mdw.showMenu` and `mdw.toggleMenu` with `"sidebars"`, `"widgets"`,
  `"layout"` or `"theme"` open the gear's dropdown with that menu beside it.
  `mdw.hideMenu` with one of them closes that menu and leaves the dropdown
  open.
- The first click on Uninstall also closes a menu open beside the dropdown.
- The gear's tooltip reads "Settings".
- Group tabs no longer touch the widget docked above them: they sit
  `groupTabTopInset` (new, default 3 px) lower in the tab bar and are that
  much shorter, so a strip of the bar shows above them. The bar's height and
  every widget's content area are unchanged; `0` restores the old look.
- Buffered text now reflows while a resize is dragged, not only when it is
  released: a widget's echo buffer, and a TabbedWidget's visible tab, are
  replayed at the new width on every mouse move. A TabbedWidget's hidden
  tabs, and an instance `reflow` without `liveReflow`, still wait for the
  release.

## 0.10.0 - 2026-12-07

### Added
- Input bar: `mdw.gameConfig.useInputBar = true` moves Mudlet's own input
  line into a strip under the prompt bar, between the docks. It is inert on
  a Mudlet without `setMainCommandLineGeometry`. Look and size through the
  `inputBar*` keys; `inputBarMaxRows` lets the field grow.
- `mdw.setInputBarVisible(on)`, `mdw.isInputBarVisible()` and
  `mdw.inputBarSupported()`, an Input Bar row in the Sidebars menu, and the
  bar in `mdw.describeLayout()`.
- `promptBarMenuGlyph`, `promptBarMatchesMain` and `promptBarPaddingX` for
  the prompt bar's button glyph, background and horizontal inset.
- `styleConsoleScrollBars` (opt-in): thin rounded scrollbars on the main
  and widget consoles.

### Fixed
- Hiding or showing the prompt bar re-seats the bottom chrome bars stacked
  on it, not only the floats anchored to that edge.

## 0.9.6 - 2026-09-24

### Fixed
- `mdw.swapPackage` no longer reports success for a swap Mudlet refused: while a
  profile save blocks the uninstall it retries for up to 15 seconds, and it
  returns `"retrying"` or `"queued"` as a second value while the swap is still
  pending.

## 0.9.5 - 2026-09-24

### Changed
- `mdw.setWidgetRows` and `mdw.setPromptGaugeValue` no longer reach Qt for a
  value, label or row position that has not changed, so repainting on every
  GMCP push costs nothing between changes.

## 0.9.4 - 2026-09-08

### Added
- Floats snap to each other and travel together; an edge-attached float leads.
- Resizing a float snaps its dragged border to nearby floats and the area edges.

### Changed
- A joined float snaps only against the float it is joined to.
- An attached float lights only the border on the side it is attached to.
- `mdw.config.floatSnapGap` is 7 (was 2), matching the edge clearance.

## 0.9.3 - 2026-09-07

### Added
- `mdw.addHeaderMenu(spec)` / `mdw.removeHeaderMenu(id)` / `mdw.headerMenus()`:
  a game package can hang a dropdown of its own in the header bar, beside Font
  Size and Theme, for choices that are a set rather than a single gear row.
  Rows take the context menu's shape (`label`, `onClick`, `separator`,
  `checked`, `keepOpen`), `items` may be a function re-evaluated on every open,
  and menus are owner-stamped and reaped with the package like widgets and gear
  rows. Game menus follow MDW's own buttons, so none of them move.
- Header menus (`mdw.addHeaderMenu`) accept a `type = "slider"` row: dragged
  rather than clicked, taking the same fields as a widget slider row and
  going through the same gesture code, so a menu can carry a volume or
  brightness control. The menu stays open while the pointer is down.
- A header-menu row can be built from SEGMENTS laid left to right - `parts`,
  each a label, a slider or a checkbox with its own click target, one of them
  `flex` to take the width the others leave. "Volume [====] [ ] Mute" is one
  row rather than three.
- A header-menu row can carry TWO actions: `onCheck` runs when the checkbox
  itself is clicked, `onClick` when the rest of the row is. That makes a list
  row whose box and whose text mean different things - a playlist tick beside
  a title that plays - without listing the same items twice.
- A header-menu row that declares neither `onClick` nor `onCheck` is inert:
  no pointer cursor, no hover highlight. A caption or a hint that lit up under
  the pointer read as a button that did nothing.

### Changed
- Two floats dragged against each other now snap `mdw.config.floatSnapGap` (2)
  pixels apart instead of edge to edge, so both panels keep a visible border
  instead of sharing one thick smeared line. Lining floats up (left-to-left,
  right-to-right) is unchanged.

### Fixed
- Clicking a checkbox or a keepOpen row in a header menu no longer throws a
  Lua error. Flipping one box rebuilt the whole card, which deletes the very
  label Mudlet is dispatching the click on; such a row now just re-reads its
  own getters and re-echoes itself, creating and destroying nothing. The same
  in-place refresh carries a re-declaration while the menu is open, so a
  checkbox the game confirms a moment later still catches up on its own.
- Gauge and slider rows no longer error on their first paint. A fresh Geyser
  label carries no stylesheet, `getLabelStyleSheet` answers nil for one, and
  `getLabelFormat` indexes that - so the first thing to echo into a gauge's
  text label (`setFgColor` is an echo) threw a Lua error per repaint. Both the
  widget rows and the new menu sliders now style that label directly before
  anything writes to it, rather than through `Geyser.Gauge:setStyleSheet`,
  which would need a front and a back stylesheet it has no reason to set.
- An open header menu now repaints when its owner re-declares it. `items` was
  read on open only, so a menu whose rows track live game state - a checkbox
  the server confirms a moment after the click - sat stale in front of the
  player until they closed and reopened it, making a tick look like it landed
  on the wrong row.

## 0.9.2 - 2026-09-06

### Added
- A float left sitting on an edge of the main console area is ATTACHED to it:
  it wears a lighter resize border, and it travels with that edge when the
  chrome moves - a sidebar dragged wider, a sidebar or the prompt bar toggled,
  a chrome bar appearing, the window resized. Each axis attaches on its own.
  Attachment is read off the float's position, so one restored from the layout
  on an edge is attached like a just-dragged one, and dragging it clear
  detaches it.

### Changed
- Snapping a float to the main console area's own edges leaves
  `mdw.config.floatSnapInset` (5) of clearance instead of landing flush, so a
  snapped panel sits a few pixels off the top bar and off the console's
  scrollbar rather than against them - the clearance the left edge already got
  from the dock gap. Snapping to another float is unchanged (still flush).

### Fixed
- Closing a floating panel with its tab x and opening it again brings it back
  where it was, instead of centring it. A sole member's x now closes its
  GROUP, the way the Widgets menu already did, so nothing destroys the record
  of where the panel was; a group closed as a whole also stays closed across a
  profile load, which it previously did not.

## 0.9.1 - 2026-09-05

### Added
- `mdw.createBar` takes a `reflow = function(bar)` callback and calls it on
  every layout pass - window resize, sidebar toggle, splitter drag,
  font-family change - and once as the bar is created. A bar's text now
  follows a drag live, the way widget content does, instead of waiting for
  the package's own ticker to repaint it. Bars without a `reflow` are
  unchanged.

### Fixed
- A font-family change re-wraps and re-centers chrome bars instead of leaving
  them laid out for the previous font's glyph width.

## 0.9.0 - 2026-09-05

### Added
- Floating groups snap while they are dragged: flush to the main console
  area's edges, and to the other floats' edges both ways round - lined up in a
  column, or sitting side by side and stacked. The right-hand edge stops short
  of the console's scrollbar, so a snapped float never covers it. The distance
  is `mdw.config.floatSnapDistance` (8); 0 restores pixel dragging. Each axis
  snaps on its own, so a float can catch the top edge and stay free sideways.
- `mdw.mainArea()` returns the main console area as `x, y, width, height` - the
  rectangle `mdw.floatPos` and the snapping both measure against.
- `mdw.restoreMainFont()` hands the main console back to the family MDW
  captured before it applied the game's own, falling back to Mudlet's bundled
  monospace if that family has gone too. A package that BUNDLES the font MDW
  renders in should call it from its `sysUninstallPackage` handler: Mudlet
  unloads a package's fonts while uninstalling it and then warns the player
  that the profile's font is missing, and that check runs after the handler.
  MDW's own full uninstall now uses the same function.

### Fixed
- A floating group came back at the default corner after a package update
  instead of where the player left it. `saveLayout` has always recorded a
  float's `x`/`y`, but `rebuildStacksFromLayout` restored a group's dock, row,
  size and active tab and never those - and for a float the position IS the
  whole placement.

## 0.8.2 - 2026-09-05

### Fixed
- `mdw.floatPos` measured the main console area from a sidebar's bare width,
  where `applyBorders` reserves that width plus `dockGap`, and took no dock gap
  off the bottom either. An anchored float sat a dock gap short on those edges -
  visibly so at a corner, where the top gap was right and the side gap was not.
  Both now use the same arithmetic; a centred float moves by at most half a
  dock gap, onto the true centre.

## 0.8.1 - 2026-09-05

### Fixed
- A float anchored `topright` or `bottomright` landed underneath the main
  console's scrollbar, which Mudlet draws inside the console's own right edge.
  Right-hand anchors now keep `mdw.config.mainScrollBarWidth` (15) clear on top
  of the margin; set it lower on a profile whose scrollbar is narrower or
  hidden. Left anchors and centred floats are unchanged.

## 0.8.0 - 2026-09-04

### Added
- `mdw.floatWidget(name, opts)` takes `opts.anchor` - `topleft`, `topright`,
  `bottomleft`, `bottomright` or `center` - and an optional `opts.margin`, so a
  package can put a floating panel in a corner instead of the centre. The
  corner is a corner of the main console area, so it follows a sidebar being
  toggled or a chrome bar being added; `mdw.floatPos` exposes the positions on
  their own. Anchored placement is exact, where a centred float still cascades
  past any float already there. An anchor also repositions a group that is
  already floating, which a bare `floatWidget` reports as `already`.

## 0.7.0 - 2026-09-04

### Added
- `mdw.addMenuItem` / `mdw.removeMenuItem` let a game package put its own rows
  in the gear dropdown, above MDW's Rebuild UI and Uninstall and separated by a
  divider. A row's label and checkbox may be getters, re-read every time the
  menu opens, so it can show live state; rows declared from `onReady` are reaped
  with the package like its widgets. `mdw.menuItems()` lists what is declared.
- `mdw.setWidgetRows` takes a `slider` row type: a gauge the player sets by
  clicking or dragging the bar, or by rolling the wheel over it, so a package
  can put volume and other 0..max settings in a widget instead of behind a
  typed command. The game gets the committed value once per gesture through
  `onChange`, and every value a drag passes through via the optional
  `onPreview`; a server push landing mid-drag no longer fights the player's
  hand.
- `mdw.rowTypes` names the row types the running MDW renders, so a package can
  declare a plain gauge where a slider is not available instead of sending a
  row type the framework does not know.

### Changed
- `mdw.setPromptGaugeStyle` skips a call that would re-apply the stylesheets a
  gauge already wears, so a package can drive it from every payload the way it
  already can with `mdw.setWidgetRows`.

## 0.6.9 - 2026-08-25

### Changed
- A game package that destroys its own widgets in its `sysUninstallPackage`
  handler should hold `mdw.deferLayoutSaves()` across that cleanup and release
  it with `mdw.resumeLayoutSaves(false)`: every `widget:destroy()` asks MDW to
  save, and a save writes from the live registry, so a handler that dismantles
  as it saves records a layout with its own widgets missing.

### Fixed
- A game package that is reinstalled - which is what a package update is -
  comes back to the player's layout instead of its own first-run defaults.
  Its widgets were reaped on the way out and the saved records that described
  them had already been spent, so a rebuild that was not a full profile load
  had nothing to restore from; MDW now re-seeds those records from the saved
  file and re-forms the groups around a rejoining package.
- A widget the player had dragged into another package's group - or into one
  of MDW's own - goes back into it after that package is reinstalled, instead
  of coming back out into a group of its own.

## 0.6.8 - 2026-08-22

### Changed
- Layout saves are batched across an operation instead of written once per
  widget. Building the UI wrote the file two dozen times and tearing it down
  three dozen, for a single package update; it is now written once at the end
  of a build, and not at all during a teardown.

## 0.6.7 - 2026-08-22

### Fixed
- Tearing the UI down no longer overwrites your saved layout. Destroying a
  widget saves the layout, so a teardown wrote the file once per widget as the
  UI came apart - dozens of times during a package update - and the last writes
  recorded a UI that was already half gone. That half-gone layout was then
  restored on the next build, which is how a widget group could come back
  collapsed after an update and stay that way. Saving is now suppressed while
  dismantling, exactly as it already was while restoring.

## 0.6.6 - 2026-08-22

### Fixed
- `mdw.debugMode` survives MDW's own scripts re-running. It was a plain
  assignment, so switching tracing on and then updating MDW switched it back
  off on the way in - losing the trace at the one moment it was most wanted.

## 0.6.5 - 2026-08-22

### Added
- Package lifecycle tracing under `mdw.debugMode`: swapping a package, reaping
  a game package's creations, and whether a reinstalled package's `onReady` was
  re-run - and if it was not, which condition stopped it. When a game package
  comes back from an update half-built there is otherwise nothing to look at,
  and "not registered", "MDW not set up" and "no onReady" look identical from
  the outside while being entirely different faults. Off unless you turn it on.

## 0.6.4 - 2026-08-22

### Fixed
- A game package that reinstalls now comes back whole. 0.6.2 re-ran its
  `onReady` at the end of `mdw.swapPackage`, which is too early: Mudlet has not
  necessarily finished, the package's scripts may not have re-seeded their
  registration, and there was nothing to run. It now happens on
  `sysInstallPackage` - the event that means Mudlet has finished - and so
  covers a package installed by hand as well as one swapped.

## 0.6.3 - 2026-08-22

### Changed
- The header bar, its menus and widget title bars now default to font size 11,
  the same as widget content and tabs. They sat a point larger, which read as
  an accident rather than a hierarchy. Only new profiles are affected - a size
  you have already chosen stays yours, and the size controls are unchanged.

## 0.6.2 - 2026-08-22

### Fixed
- `mdw.swapPackage` now re-runs the swapped package's `onReady` once the new
  copy is in, so a package cannot come back from an update with its prompt bar
  and no widgets. The hazard is MDW's own: consumer creations are reaped by
  ownership stamp, and the old copy and the new one share that stamp, so
  removal bookkeeping landing after the install takes the new copy's widgets
  with it. `onReady` is idempotent by contract, so this repairs a half-built UI
  and costs nothing when there is nothing to repair.

## 0.6.1 - 2026-08-22

### Changed
- Documented the corollary of `mdw.onTeardown` that catches package authors
  out: MDW answers its own `sysInstallPackage` by re-running `setup()`, which
  tears down first - so a consumer's teardown hook runs, and kills what it
  kills, while that same event is still being handled. Work deferred across an
  MDW install must not sit on a `tempTimer` the hook would cancel, because the
  timer is destroyed before it fires and nothing reports it.

## 0.6.0 - 2026-08-22

### Added
- `mdw.swapPackage(name, path)` - replace an installed game package with a new
  build of it, uninstall and install in one call, and get back whether Mudlet
  actually took it. A package cannot reliably do this for itself: the code
  runs inside the thing being uninstalled, so it cannot check the result, and
  Mudlet accepts an install offered before the uninstall has finished and then
  ignores it. MDW is not the package being removed, so it can. It refuses to
  swap MDW itself, which is that same problem in reverse - a package built on
  MDW is what moves MDW.

## 0.5.1 - 2026-08-21

### Added
- Documented bundling a font in a game package under a family name of its own (README and wiki Configuration): Mudlet registers package fonts by file, so a copy that keeps the upstream name can lose to a player's system-installed font unpredictably.

## 0.5.0 - 2026-08-21

### Added
- `mdw.setFontFamily(name)` / `mdw.getFontFamily()`: set the font family every MDW surface renders in from a script or a game package's own command. The name is validated against the fonts Mudlet has loaded, so an unknown one is refused (`"invalid"`, with the name as detail) instead of silently substituted by Qt; `"already"` when it is the live family, `"ok"` otherwise. `mdw.getFontFamily()` returns the preferred and the currently rendering family.
- `mdw.config.applyMainFont` (default false): opt in and MDW renders the MAIN Mudlet console in the same family. The player's own family is captured the first time MDW applies one and restored by a full uninstall, alongside their original main-console font size.
- The font family now persists in the layout file, and `mdw.resetLayout` restores it with the other saved settings.
- A font that is not installed - or that unloads for a moment while the package shipping it updates itself - falls back to Bitstream Vera Sans Mono for the session without overwriting the saved choice, and is picked back up as soon as it is available again.

### Changed
- `fontFamily` defaults to Bitstream Vera Sans Mono (Mudlet's bundled monospace) instead of JetBrains Mono NL, which MDW never shipped - a plain install no longer logs a "font not installed" fallback. Game packages seed their own face via `mdw.gameConfig.fontFamily` and ship the font file.

## 0.4.1 - 2026-08-21

### Added
- Documented bootstrapping MDW from a game package: a consumer pins a tagged `MDW.mpackage` release URL and installs/updates MDW itself; MDW never self-updates (README and wiki Getting Started).

The release tag format `vX.Y.Z` and the asset name `MDW.mpackage` are a
contract: consumers pin
`https://github.com/MorquinDevlar/mdw/releases/download/vX.Y.Z/MDW.mpackage`,
so neither may change.

## 0.4.0 - 2026-08-20

Everything since v0.2.2 (0.3.0 was never published as a release).

### Added
- **Grouped widgets (tab groups).** Drop a widget's tab onto another widget's tab bar to merge them into one tabbed group sharing a dock slot; drag a tab to reorder within the bar or tear it out to float, re-dock, or join another group; a close (x) on the active tab. Every widget now lives in a single-tab "home" group, and groups persist across reloads. `mdw.Stack.get/list/select`, `mdw.groupWidgetsIntoStack`, `mdw.addToStack` (migrates a member out of its old group), `mdw.removeFromStack`.
- **DockView-style drag and drop.** Drops are detected relative to the target widget (tab bar merges, left/right edges go side-by-side, top/bottom insert a row, bottom of a multi-column row sub-stacks) with a grey preview block and end-of-dock bands; the dragged widget is a small ghost.
- **Admin gear menu** with a two-step full uninstall (restores the main font, deletes the layout, removes registered game packages first) and **Rebuild UI**; `mdw.rebuild()`, and an automatic rebuild when MDW's scripts re-run over a live session. `mdw.notify` themed messages; theme-aware main-console background.
- **Consumer integration contract** for game packages and personal scripts: `mdw.onReady["Name"]` registry (survives MDW updates; `mdw.runReadyCallbacks(name)` for late joiners), `mdw.gameConfig` defaults, `mdw.gameSettings` persisted in the layout file, `mdw.onTeardown` hooks, `mdw.gamePackages` co-removal, `mdw.config.uiName` branding, `mdw.version`. Creations inside `onReady` are ownership-stamped and reaped by `mdw.cleanupGame(owner)` when that package alone is uninstalled.
- **Prompt-bar gauge row**: `mdw.setPromptGauges`, `setPromptGaugeValue`, `setPromptGaugeStyle`; `mdw.ensurePromptBarHeight(lines)` and `mdw.fitPromptBarHeight(lines)`.
- **Context menus**: `mdw.showContextMenu(title, items, x, y)` with separators, colored titles, checkbox rows (`checked`), `keepOpen`, and an items function for live settings menus; settings buttons via `mdw.setWidgetMenu` and `mdw.setPromptBarMenu`.
- **Widget row blocks**: `mdw.setWidgetRows(name, rows)` renders text and gauge rows (with `rightText`, `onClick`, `css`) at the top of a widget as real Geyser elements, diffed in place on every repaint.
- **Chrome bars**: `mdw.createBar`, `mdw.removeBar`, `mdw.setBarVisible` - fixed full-span strips below the header or above the prompt bar, with MDW owning border reservation, resize, theming, and teardown.
- **Scripted control**: `findWidget`, `widgetConsole`, `showWidget`, `hideWidget`, `focusWidget`, `floatWidget`, `dockWidget`, `groupWidget`, `ungroupWidget`, `setSidebarVisible`, `setPromptBarVisible`, `setDockWidth`, `setWidgetHeight`, absolute font setters (`setMainFontSize`, `setMenuFontSize`, `setWidgetHeaderFontSize`, `setPromptFontSize`, `setWidgetFontSize`) and `getFontSizes`, `scrollWidget`, `widgetText`, `describeLayout`, `resetLayout` - all return `ok, code[, detail]` and never echo.
- Multi-line prompt capture via `promptPattern` / `promptLineCount`, `usePromptTrigger`, `mdw.configure()`; `liveReflow` widget option; Font Size menu with Top Menu / Widget Header / Main Font Size / Prompt / per-widget rows.
- Headless smoke harness (`lua5.1 tests/smoke.lua`), luacheck configuration, and CLAUDE.md with the architecture invariants.

### Changed
- Overflowing group tab bars shrink to fit (spare padding first, then `..`-truncated labels) instead of spilling past the bar; glyph widths are measured with `calcFontSize` rather than estimated, which stops premature truncation.
- Dock and prompt splitters are grabbable through the dock gap; all thin-line handle styles are generated in one place; docks are padded on the window-facing edge; channel tabs are separated from the group tab above them.
- Floating widgets stay inside the main window; a header/tab-bar drag only moves a floating widget (it never docks) - docked widgets move by tearing out a tab; resize corners show hover brackets; the bottom widget of a dock column auto-fills.
- The Font Size menu's +/- rows are thin wrappers over the set-semantics setters, and a menu font change re-lays the header bar.
- The Comm example gains a Group channel and the examples register through `mdw.onReady`; `maxEchoBuffer` default is now 200; README and wiki restructured around the integration contract; repository renamed to `mdw`.

### Fixed
- Tracked elements are deleted for real on Mudlet 4.20+ (`:delete()`, consoles included) with the hide + `deleteLabel` fallback kept for 4.19-; `destroyWidgetClass` no longer leaks elements after a nil field.
- Saved groups none of whose members exist are no longer rebuilt as empty tab bars; `addToStack` no longer silently ignores a widget that already lives in a (home) group.
- Tab-reorder drag pinning the dragged tab to the bar's far edge; orphaned resize borders; a docked group's saved height on profile load; `loadExamples` honored regardless of script order; layout boundaries guarded (prompt height, dock width, corrupt layout file); update detection and the widget/menu cleanup contract; the invisible gear icon.

### Removed
- Unused `verticalInsertZone` / `sideBySideZone` config keys; dead width-lock, manual-fill, and docked-ghost drag code; the per-widget close button (replaced by the tab x); a stale copy of the WillowdaleMUD GMCP guide.

## 0.2.2 - 2026-02-18

### Changed
- Updated README and wiki documentation to reflect current header menus (Sidebars, Widgets, Font Size, Theme) and theme system

## 0.2.1 - 2026-02-17

### Fixed
- Fixed `noMenusOpen` nil error when clicking a theme in the Theme menu

## 0.2.0 - 2026-02-17

### Added
- Theme system with 8 themes: gold, fantasy, emerald, sapphire, ruby, slate, violet, copper
- Theme preview on hover in the Theme dropdown menu
- Theme and font size settings persist across sessions
- Font Size menu with header, content, and main font size controls
- Per-widget and prompt bar font offset controls
- `fontAdjust` property and `setFontAdjust()` method on Widget and TabbedWidget
- `cycleTheme()` API for sequential theme switching
- Close button SVG icon with theme-aware tinting
- Dynamic header button widths based on text content

### Changed
- Header menus restructured into 4 buttons: Sidebars, Widgets, Font Size, Theme
- Colors refactored from flat CSS strings to RGB tuple tables with theme merging
- Lock icon redesigned from filled to stroke-based outline style
- Fill/lock SVG icons use neutral gray base color, tinted at runtime per theme

### Removed
- Hardcoded CSS color values in header button and menu styles

## 0.1.1 - 2026-02-12

### Added
- Title bar buttons and corner resize handles
- Tab drag-to-reorder for `TabbedWidget`
- A configurable gap between the docks and the main console

### Changed
- Z-order handling centralized in one place, as is the border logic
- Header and content font sizes split into separate config keys

### Fixed
- PNG icon fallback for Mudlet 4.20.1 compatibility

## 0.1.0 - 2026-02-01

Initial release.
