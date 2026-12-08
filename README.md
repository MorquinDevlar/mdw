# MDW - Mudlet Dockable Widgets

MDW gives your [Mudlet](https://www.mudlet.org/) profile a custom sidebar UI. Create widget panels for vitals, inventory, communication channels, the mapper, or anything else you want to track at a glance. Drag widgets between left and right sidebars, place them side-by-side, stack them vertically, combine them into tabbed groups, or float them freely over the main display. Layouts persist across reloads.

<video src="https://github.com/user-attachments/assets/ba1fabee-ef82-47c4-9b08-7fb14d002e13" autoplay loop muted playsinline></video>

## Features

- **Dockable Sidebars**: Left and right sidebars that hold stacked or side-by-side widgets
- **Draggable Widgets**: Drag widgets by their title bar to reposition or re-dock them
- **Side-by-Side Docking**: Place multiple widgets in the same row with resizable splitters
- **Floating Mode**: Undock widgets to float freely with resize handles on all edges
- **Tabbed Widgets**: Widgets with multiple switchable tabs and an optional "all" channel
- **Grouped Widgets**: Combine separate widgets into one tabbed group by dropping a tab onto another widget's tab bar
- **Embedded Mapper**: Embed the Mudlet mapper in any widget
- **Prompt Bar**: Display your MUD prompt with colors at the bottom of the screen
- **Input Bar**: Opt-in for game packages - Mudlet's own input line, moved out of its footer row into a strip under the prompt bar (needs a Mudlet that can place its input line)
- **Themes**: Choose from multiple color themes (gold, fantasy, emerald, sapphire, ruby, slate, violet, copper) with live preview
- **Header Menus**: A gear menu whose Sidebars, Widgets, Font Size and Theme rows open those menus beside it, and whose last rows rebuild the UI or cleanly uninstall
- **Layout Persistence**: Widget positions, sizes, dock state, and visibility saved automatically
- **Overflow Modes**: Wrap, ellipsis (truncate with "..."), or hidden text clipping
- **Resizable**: Drag dock edges, widget borders, and between-widget splitters to resize
- **Game Package Integration**: A seed-table contract (`mdw.onReady`, `mdw.gameConfig`, `mdw.gameSettings`, ...) that makes script order, install order, and MDW updates irrelevant, plus prompt-bar gauges, widget row blocks, context menus, and chrome bars for building a game's UI
- **Scripted Control**: Every layout operation as a named, set-semantics function, for commands, hotkeys, and accessible interfaces

## Layout

```
+----------------+------------------------+------------------+
| Header Bar (Gear) (game menus) (game status text)          |
+----------------+------------------------+------------------+
|                |                        |                  |
|   Left Dock    |    Main Display        |   Right Dock     |
|   (widgets)    |    (Mudlet default)    |   (widgets)      |
|                |                        |                  |
| +-----------+  |                        | +--------------+ |
| |  Widget   |  |                        | |   Widget     | |
| +-----------+  |                        | +--------------+ |
| +-----------+  |                        | +--------------+ |
| |  Widget   |  |                        | |   Widget     | |
| +-----------+  |                        | +--------------+ |
|                |                        |                  |
|                +------------------------+                  |
|                |      Prompt Bar        |                  |
|                +------------------------+                  |
|                |  Input Bar (opt-in)    |                  |
+----------------+------------------------+------------------+
```

- **Header bar** spans the full window width with a gear icon (far left), then any dropdown menus a game package adds and the game's status text, if it declares one. The gear's dropdown opens the Sidebars, Widgets, Font Size and Theme menus as flyouts beside it, and its last two rows rebuild the UI (`mdw.rebuild()`) or fully uninstall MDW - registered game packages included - and reset everything it changed (`mdw.uninstall()`)
- **Left and right docks** hold widgets stacked vertically or side-by-side; drag dock edges to resize
- **Main display** is the standard Mudlet output area
- **Prompt bar** sits between the docks at the bottom, showing your MUD prompt with colors
- **Input bar**, when a game package asks for it, is the bottom-most strip between the docks: Mudlet's own input line, placed under the prompt bar instead of across the window's footer row

## Installation

1. Download the latest `MDW.mpackage` file from the releases
2. In Mudlet, go to **Packages**
3. Click **Install new package** or **Install from file** depending on your version and select the downloaded `MDW.mpackage` file

A game package built on MDW can do this for the player - see
[Bootstrapping MDW from Your Package](#bootstrapping-mdw-from-your-package).

## Quick Start

```lua
-- Create a simple widget docked to the left sidebar
local myWidget = mdw.Widget:new({
  name = "MyWidget",
  title = "My Custom Widget",
  dock = "left",
})

-- Clear and display text (clear first for reload-safe scripts)
myWidget:clear()
myWidget:echo("Hello, World!\n")
myWidget:cecho("<green>Success!\n")
```

```lua
-- Create a tabbed widget for communication channels
local comm = mdw.TabbedWidget:new({
  name = "Comm",
  title = "Communications",
  tabs = {"All", "Room", "Chat", "Tells"},
  allTab = "All",      -- "All" tab receives copies of all messages
  dock = "right",
})

-- Send a message to a specific tab (also appears in "All")
comm:cechoTo("Room", "<white>Someone says: Hello!\n")
```

## Creating Widgets

### Basic Widget

```lua
local widget = mdw.Widget:new({
  name = "Inventory",      -- Required: unique identifier
  title = "My Inventory",  -- Optional: display title (defaults to name)
  dock = "left",           -- Optional: "left", "right", or nil for floating
  height = 250,            -- Optional: height in pixels
})
```

**Note:** If a widget with the same name already exists, `Widget:new()` returns the existing widget instead of creating a duplicate. This allows scripts to be safely reloaded without errors.

### Integrating from Your Own Scripts and Packages

Register a named init function in the `mdw.onReady` registry. This is the
recommended pattern for game packages and personal scripts alike, and it
"just works" regardless of circumstances that break naive integrations:

- **Script order does not matter.** The snippet only seeds tables - it never
  calls MDW at load time, so it is safe above or below MDW in the script tree.
- **Install order does not matter.** If MDW is installed later, it runs your
  registration during its setup; if MDW is already running when your package
  installs, the last line initializes you immediately.
- **MDW updates do not matter.** The registry survives the update, and the
  rebuilt UI re-runs every registration - your widgets come back on their own.

```lua
-- Safe at any load position: this only touches tables, calls nothing.
mdw = mdw or {}
mdw.onReady = mdw.onReady or {}

mdw.onReady["MyGame"] = function()
  local vitals = mdw.Widget:new({
    name = "Vitals",
    title = "Vitals",
    dock = "left",
  })
  vitals:clear()
  vitals:echo("Ready!\n")
end

-- If MDW is already running (e.g. this package was just installed),
-- initialize now instead of waiting for the next profile load.
if mdw.isSetUp and mdw.runReadyCallbacks then mdw.runReadyCallbacks("MyGame") end
```

Pick a unique key (`"MyGame"`): if your script re-runs, the assignment
replaces your old registration instead of duplicating it. Your init function
should be safe to run repeatedly - `Widget:new()` already returns the existing
widget on a name collision, so the usual clear-then-echo pattern is enough.
MDW's shipped examples register the same way (see `MDW_Examples.lua`), so they
double as a template.

Inside a callback you can also check `mdw.version` if you rely on newer APIs.

### Config Defaults from Your Package

To change MDW's configuration before its UI is ever built (again independent
of load order), seed `mdw.gameConfig` the same way. These act as *defaults*:
the player's own saved choices (theme, font sizes, dock widths) still win.

```lua
mdw = mdw or {}
mdw.gameConfig = mdw.gameConfig or {}
mdw.gameConfig.usePromptTrigger = false        -- game drives the prompt bar itself
mdw.gameConfig.promptPattern = "^%[%d+hp"      -- multi-line prompt matcher
mdw.gameConfig.theme = "emerald"               -- default theme for new installs
mdw.gameConfig.fontFamily = "Fira Code Willowdale" -- the game ships the .ttf under its OWN family name (see below)
mdw.gameConfig.applyMainFont = true            -- also render the main console in it (opt-in; restored on uninstall)
mdw.gameConfig.useInputBar = true              -- move Mudlet's input line into the input bar (see Chrome Bars)
```

A package that bundles a font should give it a family name of its own rather
than the upstream one - `Fira Code Willowdale`, not `Fira Code`. Mudlet
registers a package's fonts with `QFontDatabase::addApplicationFont` and
tracks them BY FILE, not by family, so a player who already has the upstream
font installed ends up with two families of the same name in Qt's database.
Which one renders is undocumented and platform-dependent, and it goes wrong
only on the machines that happen to have the font, so it survives testing.
Renaming the bundled copy also leaves the player's own font untouched. Check
the licence first: renaming is required for a font whose licence declares a
Reserved Font Name, and permitted for one that does not.

**A package that bundles the font MDW renders in must hand the main console
back on its own uninstall**, by calling `mdw.restoreMainFont()` from its
`sysUninstallPackage` handler. Mudlet unloads a package's fonts as part of
uninstalling it and then checks whether the profile's display font still
exists - moving the profile to the bundled default and warning the player if
it does not. That check runs after your handler, so the family has to be off
the console by the time it returns; re-resolving instead sees nothing wrong,
because Mudlet raises the event BEFORE it unloads the fonts.
`mdw.restoreMainFont()` puts back the family MDW captured before it applied
yours (or Mudlet's bundled monospace, if that one has gone too) and is a no-op
when MDW never touched the console. An update pays one repaint: the reinstall
applies your family again.

### Gauges in the Prompt Bar

A game package can declare a row of real Geyser gauges (HP, mana, balance,
whatever fits the game) rendered above the prompt text. MDW owns their
geometry and lifecycle - equal widths capped at `promptGaugeMaxWidth`,
relaid on every resize, cleaned up on teardown - while your package owns
styles and values. Declare the row inside your `onReady` function so it is
re-registered on every rebuild, exactly like widgets:

```lua
mdw.onReady["MyGame"] = function()
  mdw.setPromptGauges({
    { id = "hp",
      front = "background-color: rgba(60,160,80,60%); border-radius: 4px;",
      back  = "background-color: rgba(40,130,55,20%); border: 1px solid #333; border-radius: 4px;",
      fgColor = "#dddddd", fontSize = 8 },
    { id = "mana", front = "...", back = "..." },
  })
end
```

Then feed it from your GMCP handlers - both calls are safe at any time,
including while MDW rebuilds:

```lua
mdw.setPromptGaugeValue("hp", vitals.hp, vitals.maxhp, "HP " .. vitals.hp)
mdw.setPromptGaugeStyle("hp", lowHpFillCss)  -- e.g. color bands; nil keeps a part
```

A `setPromptGaugeValue` call whose value, maximum and label all match what the
gauge already shows is skipped, and so is a `setPromptGaugeStyle` call whose
stylesheets all match what it is already wearing - so feeding both from every
payload costs nothing between changes (the same rule as the widget rows).

`mdw.setPromptGauges(nil)` removes the row (call it from your package's
uninstall handler). The prompt bar grows if needed so the row plus one line
of prompt text always fit; the player's dragged bar height is respected
otherwise. For a fully content-driven bar (the web-client model), call
`mdw.fitPromptBarHeight(lines)` whenever your settings change what the bar
shows: it sizes the bar to exactly `lines` text lines plus any gauge row,
shrinking as readily as growing - a bar showing only gauges collapses
around them. The splitter still lets the player re-adjust by hand.

### Rows Inside a Widget (Gauges, Sliders and Text)

For widgets that are really a stack of bars and labels (combat panels,
group rosters), `mdw.setWidgetRows` renders real Geyser elements at the top
of a plain widget's content area, with the console keeping whatever space
remains below:

```lua
mdw.setWidgetRows("Combat", {
  { id = "hdr", type = "text", text = "<136,136,136>PLAYER:", height = 14 },
  { id = "hp", type = "gauge", value = hp, max = maxhp, text = "HP " .. hp,
    front = fillCss, back = trackCss },
  { id = "foe1", type = "text", text = "<200,200,200>a goblin",
    onClick = function() send("target #1") end },
  { id = "mate1", type = "text", text = "<232,220,200>Farquin",
    rightText = "<136,136,136>L2 middle" },
})
```

A row's optional `rightText` puts a second, right-aligned text on the same
strip - the web clients' space-between header line (name on the left, rank
on the right). Over a text row it simply overlays: row labels use the
proportional UI font, so there is no column to split at, each text runs from
its own edge, and the row's `onClick` still belongs to the whole strip. Over
a gauge or slider row it carves out a slice instead (`rightWidth`, default
`cfg.rowRightWidth`) - a bar cannot run under the words - never taking more
than half the row. A text row may also carry its own `css`, which is how a
rule between blocks is drawn:

```lua
{ id = "sep", type = "text", text = "", height = 6,
  css = "background-color: rgba(0,0,0,0%); border-top: 1px solid rgb(58,53,48);" }
```

A `slider` row is a gauge the player can set - a volume control, a brightness
setting, anything the game holds a 0..`max` number for:

```lua
{ id = "vol_music", type = "slider", value = 70, max = 100, text = "Music 70",
  front = fillCss, back = trackCss, step = 5,
  onChange = function(value) send("music volume " .. value) end,
  onPreview = function(value) relabel("Music " .. value) end }
```

Clicking the bar sets the value at the click position, dragging keeps setting
it while the button is held, and the mouse wheel steps by `step` (default
`cfg.rowSliderStep`, 5) - up increases, down decreases, both clamped to
0..`max` (`max` defaults to 100). There is no knob: the fill follows the
pointer. Its callbacks:

| Callback | When |
|----------|------|
| `onChange(value)` | Once per gesture, with the committed integer: the mouse release that ends a click or a drag, and each wheel notch that actually moves the value |
| `onPreview(value)` | Optional. Each value a drag passes through, so a renderer can relabel the bar (or apply the volume live) while the player is still holding the button |

`mdw.rowTypes` names the row types the running MDW renders
(`{ text = true, gauge = true, slider = true }`). Check it the way you check any
other capability - `mdw.rowTypes and mdw.rowTypes.slider` - and declare a plain
`gauge` in the slider's place on a build that lacks it, so a volume row still
shows its level there.

The row's `text` is always the game's to write - MDW never invents a label -
so use `onPreview` to keep it in step with the pointer. While a drag is armed,
a `setWidgetRows` call takes the row's new `text`, styles and callbacks but
leaves the *value* alone: a server push landing mid-drag must not fight the
hand. The first repaint after the release applies whatever the game declares.

Call it from your renderer on every GMCP push: rows are diffed by their
`(type, id)` sequence and updated in place when unchanged, so per-combat-beat
repaints never recreate Qt elements - and a value, stylesheet or row position
is only re-applied when it changed. MDW owns layout, resize, tab-switch
visibility, z-order, and teardown. Rows that would overflow the widget are
hidden. Pass nil to clear.

### Settings Menus (Checkbox Toggles)

`mdw.showContextMenu` rows can carry `checked` (draws a `[x]`/`[ ]` text
checkbox) and `keepOpen` (the menu re-renders in place after the click).
Pass a FUNCTION instead of an items array and it is re-evaluated on every
render, so checkbox states stay live. Two buttons hang menus where the web
clients put them - a vertical-ellipsis in the prompt bar's corner and in a
widget's top-right:

```lua
mdw.setPromptBarMenu(itemsFn, "Prompt Bar")   -- nil removes; survives rebuilds
mdw.setWidgetMenu("Combat", itemsFn, "Combat") -- dies with the widget
```

### Persisted Game Settings

`mdw.gameSettings` is a free-form table saved into MDW's layout file and
restored before your `onReady` runs. Namespace by package name
(`mdw.gameSettings["MyGame"] = { ... }`), mutate at will, and call
`mdw.saveLayout()` to persist - the natural home for menu toggles like the
ones above.

### Rows in the Gear Menu

The gear dropdown holds MDW's own rows: Sidebars, Widgets, Font Size and
Theme at the top, each opening its menu beside the dropdown, and Rebuild UI
and Uninstall at the bottom. Your package can put its own between them - a
diagnostics panel, a mode switch, anything that belongs to the UI rather than
to one widget:

```lua
mdw.addMenuItem({
  id = "connstats",
  label = "Connection Stats",
  checked = function() return mdw.isWidgetShown(mdw.widgets["Connection"]) end,
  onClick = function() mdw.toggleWidget("Connection") end,
})
```

Declare rows from your `onReady` callback, on every build: a known `id`
replaces its row in place, so re-declaring never duplicates or reorders. Rows
declared there are stamped with your package and reaped with it, the same as
your widgets; `mdw.removeMenuItem(id)` withdraws one by hand.

`label` and `checked` may each be a **function** instead of a value. The gear
menu is rebuilt every time it opens, so a getter is read then - which is how
the row above shows a live tick without your package repainting anything. A
`checked` of `nil` draws no checkbox; `false` draws an empty one.

Your rows come after the four submenu rows, with a divider on each side, and
MDW's last two stay at the bottom: Uninstall must not move down under the
pointer of someone who has opened that menu a hundred times.

### Your Own Menu in the Header Bar

When the choices are a set rather than a single action - combat modes, map
layers, channel filters - give them a dropdown of their own in the header,
after the gear, instead of stacking rows in the gear:

```lua
mdw.addHeaderMenu({
  id = "combat",
  title = "Combat",
  items = function() return {
    { label = "Auto-attack", checked = mdw.gameSettings.MyGame.auto,
      keepOpen = true, onClick = function() toggleAuto() end },
    { separator = true },
    { label = "Reset counters", onClick = function() send("reset") end },
  } end,
})
```

Rows are the same shape as a context menu's: `{ label, onClick }` actions,
`{ separator = true }` dividers, `checked` for a `[x]`/`[ ]` box, `keepOpen`
to re-open the menu after the click so a toggled box redraws. `items` may be
a **function** returning the array - it is re-evaluated on every open, so the
menu can list what exists right now (your open channels, the current room's
exits); `label` and `checked` may be getters for the same reason. `title` is
the button's text and must be a plain string: the bar is laid out from its
glyph width once, not re-measured per open, so keep it short.

A row that declares `onCheck` as well as `onClick` has two targets: the
checkbox runs `onCheck` (and always re-opens the menu, since the player is
watching the box they ticked), the rest of the row runs `onClick`. That gives
a list row whose box and whose text mean different things - a tick beside a
title that plays - without listing the same items twice. A row with neither
callback is inert: no pointer cursor, no hover highlight, since a caption that
lights up under the pointer reads as a button that does nothing.

A `type = "slider"` row is dragged rather than clicked. It takes the same
fields as a widget slider row (see [Rows Inside a Widget](#rows-inside-a-widget-gauges-sliders-and-text)) -
`value`, `max`, `step`, `text`, `front`, `back`, `fgColor`, `fontSize`,
`textStyle`, `onChange`, `onPreview` - and goes through the same gesture code,
so the drag behaves identically on both surfaces. It carries no label and no
checkbox, and the menu stays open while the pointer is down. Declare it inside
an `items` function with `value` read from your own state, so every open opens
at what the game currently holds.

A row can also be built from segments laid left to right with `parts`, each
with its own hit zone - "Volume [====] [ ] Mute" is one row rather than three:

```lua
{ parts = {
    { label = "Volume" },
    { type = "slider", flex = true, value = vol, max = 100,
      onChange = function(v) setVolume(v) end },
    { label = "Mute", checked = muted, onCheck = function() toggleMute() end },
  } }
```

Each part is a label (with optional `checked` and `onClick`/`onCheck`) or a
slider, and takes the same fields it would as a whole row. One part may be
`flex` to take whatever width the fixed ones leave; a flex segment never
shrinks below 12 glyphs, so a slider in a crowded row stays something a
pointer can aim at. A segment with no callback is inert, like a row with none.

Re-declaring a menu that is currently OPEN repaints it in place: pass the same
`id` to `mdw.addHeaderMenu` from your own data handler and a checkbox the
server confirms a moment after the click catches up on screen, instead of
sitting stale until the player closes and reopens the menu.

Declared from `onReady` on every build, like your gear rows: a known `id`
replaces its menu in place, the declaration is stamped with your package and
reaped with it, and it survives an MDW update without your scripts re-running.
`mdw.removeHeaderMenu(id)` withdraws one by hand.

Your menus come after the gear, in the order you declare them, so the gear
stays where the player has learned it is when a package adds a menu.

### Your Status in the Header Bar

The header's open stretch after the last menu button can carry one line of
your own text in up to three parts: a left part straight after the buttons, a
centre part on the middle of the window, and a right part flush with the
window's right edge. It suits a short status the player glances at - who they
are playing, a session clock, versions - without giving up a row of the main
window to a [chrome bar](#chrome-bars):

```lua
mdw.setHeaderStatus({
  center = "<196,163,90>Playing as: <153,153,153>" .. name,
  right = "<153,153,153>Connection time: " .. clock,
})
```

Each part is one line of `decho` text in the header's own font and size, and
`nil` or `""` leaves that part empty; `mdw.setHeaderStatus(nil)` (or `{}`)
clears all three. Keep it ASCII: widths are measured one column per byte of
the text without its colour tags. Spaces are painted as typed, so a run of
them is a gap of that many columns (a label renders HTML, which would
otherwise fold it into one). A click on the text closes an open menu, as a
click on the bar does.

MDW owns where the text sits. It follows every route that moves a button (a
menu font change, a game menu added, removed or retitled) and a window resize,
and it never lets the text reach a button. The centre part is centred on the
window's width, the middle of the whole header row rather than of the open
stretch. Where that would bring it closer than `mdw.config.headerStatusGap`
to what stands on its left (the buttons, or the left part's text) or to the
right part's text, it slides aside just far enough to keep that gap on both
sides. When the parts do not fit together, MDW hides whole parts in a fixed
order: the centre part first, then the left, then the right, and it never
shows a part while one later in that order is hidden.

To shed pieces yourself instead of losing a whole part, call
`mdw.headerStatusColumns()` and declare the richest text that fits. It gives
the columns open for all the parts together, at the menu font, with room kept
for three gaps (one after the buttons and one on each side of the centre
part), and 0 while the header is not built. A status whose parts together
are no longer than that count is always shown whole, whichever parts it has:

```lua
local cols = mdw.headerStatusColumns()
local who, full = "Playing as: " .. name, "Connection time: " .. clock
mdw.setHeaderStatus({
  center = (#who + #full <= cols) and who or nil,
  right = (#full <= cols) and full or clock,
})
```

Call it as often as the text changes; a clock declared once a second is what
it is built for. A call that changes nothing reaches no label, and a new text
is only re-echoed. The left and right parts move only when the buttons, the
menu font or the window width do; the centre part moves with those too, and
when it has slid aside and the text it keeps its gap from changes length.
Declare it from `onReady` and it carries your package's stamp, which it keeps
when your timer or GMCP handler re-declares it later; your package's
uninstall clears it. The declaration also survives an MDW update or rebuild,
so the rebuilt header shows your last text before your next call. Re-declare
after a header-layout change you care about (your own menu retitled, say) if
you pick the text with `headerStatusColumns()`.

### Context Menus for Your Widget Content

For "click a thing, act on it" content (inventory items, quest rows), open a
transient action menu at the mouse instead of scattering per-action links:

```lua
widget.content:dechoLink("<200,200,200>iron sword", function()
  mdw.showContextMenu("iron sword", {
    { label = "Wield", onClick = function() send("wield sword") end },
    { separator = true },
    { label = "Drop",  onClick = function() send("drop sword") end },
  })
end, "item actions", true)
```

The menu closes on click-away and behaves like MDW's own dropdowns (theming,
z-order), drawn as a rounded card with the title above a divider line. Pass
`x, y` after `items` to position it explicitly. A string title renders in
the theme accent; pass `{ text = "iron sword", color = { 200, 200, 200 } }`
to render it in the clicked item's own color instead.

### Placing a Float in a Corner

A panel that belongs in a corner rather than in a dock - a HUD readout, a
diagnostics pane - is floated with an anchor:

```lua
mdw.floatWidget("Connection", { anchor = "topright" })
```

The corner is a corner of the **main console area**: what is left once the
visible sidebars, the header, the prompt bar and any chrome bars are taken
out - measured the same way `applyBorders` reserves those strips, `dockGap`
included, so every edge of a corner shows the same margin. Turn a sidebar off
and the same anchor reaches the window edge. The positions themselves are
available as `mdw.floatPos(anchor, w, h, margin)` if you are placing something
of your own.

A right-hand anchor also keeps `cfg.mainScrollBarWidth` (15) clear on top of
the margin: Mudlet draws the main console's scrollbar inside the console's own
right edge, so an anchor measured to that edge alone puts the panel underneath
it. Left anchors and centring are untouched.

A float the player DRAGS snaps when an edge comes within
`cfg.floatSnapDistance` (8) of the main console area's edges or of another
float's - left-to-left and right-to-right so panels line up, right-to-left and
bottom-to-top so they sit side by side or stacked. Each axis is decided on its
own; 0 turns it off.

WHICH floats offer those edges is narrowed: a float already JOINED to another
aligns to the float it is joined to and to nothing else, while one joined to
nothing sees every float on screen. Otherwise a panel with two misaligned
panels above it gets a left-edge target from each, a few pixels apart, with no
way to tell which one it landed on. The wide pool is what a column is built
from; the narrow one is what keeps it tidy once it exists.

RESIZING a float snaps too: the border being dragged lands on the same lines -
the area's edge, a neighbour's matching edge (flush), or a `cfg.floatSnapGap`
off its facing one - so a panel can be pulled out to exactly the width of the
one above it. A corner decides each axis on its own, and the size clamps still
run after, so a line the clamp cannot reach simply does not take. A float this
one carries is left out where its line would track the drag: on the axis it is
joined by, and on any axis when the left or top border is dragged, since that
moves the origin every follower rides on. A follower BELOW stays a target for a
width drag, so a column can be given one width from either end.

Two floats snapped AGAINST each other keep `cfg.floatSnapGap` (7) between their
containers. Each float paints its border OUTSIDE its container, so the gap the
player sees is that minus two border widths - which is why the figure is
`cfg.floatSnapInset` plus `cfg.resizeBorderWidth`: a stack of snapped panels
then sits the same distance apart as the top one sits off the chrome. The
line-up alignments take no gap - left-to-left is the same edge on both floats.

Against the area's own edges it snaps `cfg.floatSnapInset` (5) short rather
than flush, so a snapped panel sits a few pixels off the top bar and the window
edge instead of against them. The left edge takes no inset of its own - the
area already starts a `dockGap` past the sidebar, which is the clearance the
other three are being given. The right edge stops short of
`cfg.mainScrollBarWidth` as well, so a snapped float never covers the console's
scrollbar.

A float left sitting on one of those edges is ATTACHED to it: it travels with
the edge when the chrome under it moves - a sidebar dragged wider, a sidebar or
the prompt bar toggled, a chrome bar appearing, the window resized. It says so
by lighting its resize border ALONG THAT EDGE ALONE, corner arms included - the
lighter line names the edge the panel will follow, so the sides it is free on
keep the plain border. Each axis attaches on its own, so a panel against the
right edge follows the sidebar in while keeping its own height off the top.

Two floats left sitting against each other are JOINED: BOTH light the borders
where they meet, and one of them travels with the other - whether that one is
dragged, resized, or carried along by an edge of its own. Exactly one of a
joined pair follows, and which one is the whole rule:

- A float attached to a chrome edge on that axis NEVER follows on it. **The
  edge is boss**: nothing a player snaps onto a sidebar-, top- or
  bottom-attached panel can drag it off its edge. This also reverses the pair,
  so a panel resting on a bottom-attached one follows it UP when the prompt bar
  takes the edge with it - the only way a column can grow off the bottom of the
  screen.
- Otherwise the float on the FAR side follows, so a column hangs off its top
  panel and a row off its leftmost. Dragging the anchor takes the group along;
  dragging a follower pulls that one out of the group, which a symmetric
  relation would make impossible.
- Two floats both attached to edges on that axis are both boss; neither
  follows.

Direction is decided per pair and can never come out both ways, so there are no
cycles. Joins chain, so a column of three moves as three, and a follower tracks
the EDGE it is joined to rather than the anchor's origin: growing a panel
downwards pushes the one below it down, growing it upwards leaves it alone. On
the other axis the follower keeps its own offset, so an aligned column stays
aligned - unless an edge holds it there, in which case only the joined axis
moves. Only the TOUCHING snaps join - two panels merely lined up left-to-left
are aligned, not joined - and the extents have to overlap on the other axis, so
panels at opposite corners never catch each other.

Both relations are derived from where the floats ARE
(`mdw.refreshFloatAttachments` runs one pass over the float layer on every
geometry change), never stored: a layout restored from file is joined exactly
as a just-dragged pair is, and dragging a float clear of everything detaches it
with nothing to invalidate. Edge attachment is reported as `anchorX`/`anchorY`, the joined sides as the
`stuckSides` set. Attachment applies to a float the player put on an edge; a
corner ANCHOR (above) places a panel a `cfg.floatMargin` off the edges, which
is not on them.

Anchored placement is exact - no cascade. A centred float steps down-and-left
past any float already there so titles stay visible, because a centred reveal
has no opinion about where it lands; a caller who named a corner does, so two
panels anchored to the same corner sit on top of each other.

Placement is a one-off, not a rule: MDW saves a float's `x`/`y` in the layout,
and every reveal - the scripted `mdw.showWidget`, the Widgets menu, the tab x
undone - brings a hidden float back where it was. (Only a group that remembers
a DOCK comes back floating in the centre from the menu, since there is no way
to drag it home.) So anchor it once, on your first run, and the player's own
arrangement wins from then on.

### Reacting Without Owning Widgets

If a script only needs to *react* to MDW coming up (start GMCP feeds, hook
triggers), the `mdwReady` event still fires after every setup:

```lua
registerAnonymousEventHandler("mdwReady", function() ... end)
```

Note the event will not fire for a script loaded while MDW is already up -
check `mdw.isSetUp` after registering, or just use the `onReady` registry,
which handles this for you.

In triggers and GMCP handlers, guard lookups - events can fire in the brief
gap while MDW rebuilds during a package update:

```lua
local w = mdw.Widget.get("Vitals")
if w then w:cecho("<green>HP up\n") end
```

### Custom Elements Beyond Widgets

Everything you create through MDW's APIs - widgets, gauges, rows, menus - is
cleaned up by MDW automatically. If your package needs something MDW has no
class for (an extra label, its own console), create it with raw Geyser
**inside your `onReady` function** and hand it to MDW's element registry:

```lua
mdw.onReady["MyGame"] = function()
  local badge = mdw.trackElement(Geyser.Label:new({
    name = "MyGame_Badge", x = 10, y = 10, width = 60, height = 20,
  }))
end
```

Tracked elements are destroyed at every teardown, and because `onReady`
re-runs at every setup, your element rebuilds correctly through MDW updates -
the widget lifecycle, for anything you make. Event handlers get the same
treatment through `mdw.registerHandler(event, name, fn)`. Two caveats: on
Mudlet 4.19 and older consoles cannot be deleted (only hidden), so a rebuilt
same-named console still holds its old content - clear yours at creation if
that would be stale (harmless on 4.20+, where MDW deletes them for real);
and creation must happen in `onReady`, never at script-load time.

For runtime state MDW cannot see at all - `tempTimer`s, `tempTrigger`s,
references into UI that is about to go away - register a named teardown
hook, the mirror image of `onReady`:

```lua
mdw.onTeardown = mdw.onTeardown or {}
mdw.onTeardown["MyGame"] = function()
  if myTicker then killTimer(myTicker) myTicker = nil end
end
```

It runs at the start of every teardown (package updates and rebuilds
included), while the UI still exists. Without it, anything your `onReady`
starts on every setup and never stops would duplicate across each rebuild.

**The corollary catches people out.** MDW answers its own `sysInstallPackage`
by re-running `setup()`, and that tears down first - so your teardown hook
runs, and whatever it kills is killed, *while you are still handling the same
event*. Work you defer across an MDW install must therefore not depend on a
`tempTimer` your own hook would cancel: the timer is destroyed before it can
fire, and nothing says so. Call it directly out of the event instead, or arrange
for the hook not to reach it. The same applies to any handler of yours that
runs alongside MDW's on a shared event - handler order is not yours to choose.

### Branding and One-Button Uninstall

Two more seeds turn MDW's chrome into *your game's* UI:

```lua
mdw.gameConfig = mdw.gameConfig or {}
mdw.gameConfig.uiName = "WillowdaleUI"      -- admin menu: "Uninstall WillowdaleUI"

mdw.gamePackages = mdw.gamePackages or {}
mdw.gamePackages["WillowdaleMUDUI"] = true  -- your mfile "package" name
```

`uiName` is used verbatim wherever MDW names the whole UI (the admin menu's
uninstall entry, the ready message). `mdw.gamePackages` registers your
package for co-removal: the admin menu's full uninstall removes every
registered package first - your own `sysUninstallPackage` handler runs while
MDW's APIs are still alive - and then MDW itself, so the player's one button
takes down the entire UI. It is a set keyed by package name, so re-running
scripts cannot duplicate an entry.

Registration also works in the other direction. Everything created while
your `onReady` callback runs - widgets, groups, chrome bars, adopted
elements, handlers, the prompt-bar declarations - is stamped with your
registration key. If your package alone is uninstalled while MDW stays, MDW
reaps exactly your creations automatically (`mdw.cleanupGame(owner)` is also
directly callable). When your `onReady` key differs from your package name,
register the mapping as the set value: `mdw.gamePackages["MyPkg"] =
"MyOnReadyKey"`. Only creations made inside `onReady` carry the stamp -
anything you build lazily (from a GMCP handler, say) remains yours to
remove. A package *update* survives the reap: your reinstalled scripts
re-seed the registrations and the late-join line rebuilds your UI, and MDW
re-seeds your widgets' saved placement before that rebuild runs, so the player
gets their layout back rather than your first-run defaults.

**If you destroy your own widgets in your uninstall handler, hold the layout
save first.** Every `widget:destroy()` asks MDW to save, and a save writes
`layout.widgets` from the *live* registry - so a handler that dismantles as it
saves writes a layout file with your widgets missing, and an update then
restores that. MDW's own reap holds the lock for the same reason, but which of
the two `sysUninstallPackage` handlers Mudlet runs first is not yours to
choose:

```lua
function myGame.onUninstall(_, package)
  if package ~= "MyPkg" then return end
  local held = mdw and mdw.deferLayoutSaves and mdw.resumeLayoutSaves
  if held then mdw.deferLayoutSaves() end
  -- ... destroy your widgets, remove your bars, withdraw your registrations
  if held then mdw.resumeLayoutSaves(false) end   -- release WITHOUT writing
end
```

`resumeLayoutSaves(false)` releases without writing: the layout worth keeping
is the one from before the uninstall started, and it is already on disk.

### Chrome Bars

For fixed strips that are chrome rather than widgets - a status line, a
second prompt-style bar - `mdw.createBar` places a full-span bar between the
docks: `edge = "top"` bars stack downward below the header, `edge =
"bottom"` bars stack upward above the prompt bar. MDW owns geometry (border
reservation, window resize, sidebar interplay, theme restyle, teardown);
you own the content. Create from `onReady`, like widgets:

```lua
mdw.onReady["MyGame"] = function()
  local bar = mdw.createBar({
    name = "MyStatus",
    edge = "top",
    console = true,          -- a MiniConsole to render into
    reflow = renderMyStatus,  -- repaint; called on every layout pass
    -- height = 24,          -- default mdw.config.barHeight
    -- lines = 2,            -- or size it to rows of text (see below)
    -- css = "...",          -- custom background; omit for the theme's
  })
end
```

Give a bar a `reflow` and MDW calls it whenever the bar's width changes -
window resize, sidebar toggle, splitter drag, font-family change - and once
as the bar is created, so the callback is the only place that has to paint
it. This is the bar's half of `Widget:reflow`: MDW replays a widget's echo
buffer for it, but a bar has no buffer, so the owner supplies the repaint. It
runs on every mouse move of a live drag, unlike a widget's own instance
`reflow` (which waits for the release unless `liveReflow` is set), so it must be a cheap repaint from state - clear the console and redraw, no
buffering and no `send`. A bar without a `reflow` behaves as before: MDW
resizes it and leaves its content alone.

A bar's console is seated so its text sits vertically centered in the strip
(a MiniConsole paints from its top edge, so it would otherwise hug the top),
with the remaining space below still usable by a bar that renders more than
one line.

For a bar that shows a set number of text rows, pass `lines` instead of a
`height`. The bar is then that many line boxes of the content font tall,
plus `mdw.config.barTextPadding` above and below (`mdw.barHeightForLines(n)`
gives the figure), and its console is seated on the whole block, so a
two-line bar shows both rows centered in the strip. A pixel height can do
neither, and it stays put when the font changes. A bar sized in lines is
refitted on every layout pass, so it follows a font family changed while the
UI is up; the content font size only changes in a setup, which builds every
bar anew at the new size. Write the rows with `\n` between them and keep each
one shorter than the console's wrap width: a MiniConsole shows only its last
lines, so a row that wrapped would push the first one out of sight.

A bar created with `visible = false` is first painted when it is shown.
`mdw.removeBar(name)` destroys a bar; `mdw.setBarVisible(name,
false)` hides it and returns its strip to the main console. Going through MDW here
is not optional politeness: Mudlet's `setBorder*` is global state that MDW
re-applies on every reconnect, so border space reserved behind its back
would be clobbered.

#### The Input Bar

One strip MDW draws itself, when a game asks: the **input bar**, which moves
Mudlet's own main input line out of the footer row that spans the window and
into a strip at the bottom of the main display - between the docks, under the
prompt bar, the way a web client puts its input field under the game text.
It is the real line, so history, tab completion, key bindings and the password
box all come along. Seed it like any other config default:

```lua
mdw.gameConfig.useInputBar = true
-- Optional look; unset colours follow the theme (mainBackground for the
-- strip, menuBackground for the field, widgetForeground for its text).
mdw.gameConfig.inputBarBackgroundRGB = { 17, 16, 16 }
mdw.gameConfig.inputBarFieldBackgroundRGB = { 51, 51, 51 }
mdw.gameConfig.inputBarFieldForegroundRGB = { 255, 255, 255 }
mdw.gameConfig.inputBarFieldRadius = 5    -- px (default 4)
mdw.gameConfig.inputBarFieldPadding = 10  -- px inside the field, every side (default 6)
mdw.gameConfig.inputBarFieldPaddingY = 4  -- top and bottom only, when they differ (default: as above)
mdw.gameConfig.inputBarMaxRows = 5        -- rows the field grows to, pushing the prompt bar up (default 1; Mudlet caps at 10)
mdw.gameConfig.inputBarPaddingTop = 4     -- the strip around the field (defaults 4/10/6/10)
mdw.gameConfig.inputBarPaddingRight = 10
mdw.gameConfig.inputBarPaddingBottom = 6
mdw.gameConfig.inputBarPaddingLeft = 10
```

- **It needs a Mudlet that can place its input line**
  (`setMainCommandLineGeometry` and `Geyser.MainCommandLine`). On any other
  the bar is inert: nothing is built, no border counts it, and the gear's
  Sidebars menu does not offer it. `mdw.inputBarSupported()` says which you have.
- **The player turns it on and off** from the **Input Bar** row of the gear's
  Sidebars menu (persisted in the layout like the prompt bar's). From a script:
  `mdw.setInputBarVisible(on)` returns `ok, code` - `"ok"`, `"already"`,
  `"unsupported"` (this Mudlet cannot place the line) or `"disabled"` (no
  game asked for the bar, or the UI was built before one did -
  `mdw.rebuild()` brings it in) - and `mdw.isInputBarVisible()` reads it.
- **One row, until it needs more.** The field starts one row of the main
  console's font tall, plus its padding. Text that wraps or a Shift+Return
  grows it up to `inputBarMaxRows` rows (default 1), pushing the prompt bar
  up; past that it scrolls inside the field. MDW re-measures when the main
  console's font or size changes, whoever changed it.
- **The footer row goes with it.** While the line is placed, Mudlet hides
  the footer row: its replay, logging, emergency-stop and time-stamp buttons
  stay reachable from Mudlet's Toolbox and Options menus, but its search
  field and latency readout have no other place. When the player sends the
  line home with Mudlet's Compact input line toggle, MDW follows: the strip
  goes, its height returns to the main display, and the bar is recorded as
  off until they turn it on again.
- The field's look is a style sheet on the main input line, which is the
  footer row's line too: MDW clears it when the bar is hidden or torn down,
  so a script's own `setCmdLineStyleSheet("main", ...)` does not survive the
  bar being switched off.

#### Prompt Bar and Scrollbar Look

Opt-in seeds for a game that wants the terminal look of a web client:

```lua
mdw.gameConfig.promptBarMenuGlyph = "\226\152\176" -- the settings button's glyph (default U+22EE vertical ellipsis)
mdw.gameConfig.promptBarMatchesMain = true         -- paint the prompt bar in mainBackground, with no resting line over it
mdw.gameConfig.promptBarPaddingX = 10              -- one horizontal inset for prompt text, gauges and button (lines up with an input bar's field)
mdw.gameConfig.styleConsoleScrollBars = true       -- thin rounded scrollbar handles on the main and widget consoles
mdw.gameConfig.consoleScrollBarHandleRGB = { 58, 53, 48 }
mdw.gameConfig.consoleScrollBarHandleHoverRGB = { 90, 82, 74 }
```

`styleConsoleScrollBars` goes through `setProfileStyleSheet`, which REPLACES
any profile style sheet the player set - Mudlet has no getter to merge with.
MDW hands the sheet back empty when the UI is torn down.

### Version Exposure

Expose your package's version as a plain field assigned at script-load
time, matching your mfile: `mygame.version = "1.2.0"`. MDW does this
(`mdw.version`), and any script can then read another package's version at
runtime with a guarded lookup (`mdw and mdw.version`) - never at load time,
where the other package may not have loaded yet.

### Bootstrapping MDW from Your Package

A game package can install MDW for the player instead of asking them to
install two packages - most UI authors cannot have the game server push a
second package for them. The rule that makes this safe: **MDW never updates
itself.** A framework swap is only safe when the thing built on it says so,
so your package pins the exact MDW release it was tested against and is the
only thing that ever moves that pin. Releases are tagged `vX.Y.Z` and always
carry the asset `MDW.mpackage`, so
`https://github.com/MorquinDevlar/mdw/releases/download/vX.Y.Z/MDW.mpackage`
is a stable URL - that is the contract. Raise the pin and your minimum
together when you adopt a newer MDW API; never pin "latest".

```lua
-- Bootstrap MDW: install the release this package was tested against when
-- MDW is missing or older than the minimum. Never downgrades a newer MDW.
mygame = mygame or {}
mygame.packageName = "MyGameUI"   -- must match your mfile "package"
mygame.mdwMinVersion = "0.4.0"
mygame.mdwUrl = "https://github.com/MorquinDevlar/mdw/releases/download/v0.4.0/MDW.mpackage"

local function versionAtLeast(have, want)
  if type(have) ~= "string" then return false end
  local h, w = {}, {}
  for n in have:gmatch("%d+") do h[#h + 1] = tonumber(n) end
  for n in want:gmatch("%d+") do w[#w + 1] = tonumber(n) end
  for i = 1, math.max(#h, #w) do
    local a, b = h[i] or 0, w[i] or 0
    if a ~= b then return a > b end
  end
  return true
end

function mygame.ensureMdw()
  if versionAtLeast(mdw and mdw.version, mygame.mdwMinVersion) then return true end
  if mygame._mdwDownload then return false end   -- one attempt per session
  local file = getMudletHomeDir() .. "/MDW.mpackage"
  mygame._mdwDownload = file
  cecho(string.format("\n<yellow>[%s]<reset> Fetching MDW %s...\n",
    mygame.packageName, mygame.mdwMinVersion))
  downloadFile(file, mygame.mdwUrl)
  return false
end

-- Swap only once the file is on disk, so a failed download leaves the old
-- MDW (and your UI) running. MDW saves its layout on uninstall and rebuilds
-- your UI from your onReady registration when the new version installs.
registerNamedEventHandler(mygame.packageName, "mdwDownloadDone", "sysDownloadDone",
  function(_, path)
    if path ~= mygame._mdwDownload then return end
    if table.contains(getPackages(), "MDW") then uninstallPackage("MDW") end
    installPackage(path)
    os.remove(path)
  end)
registerNamedEventHandler(mygame.packageName, "mdwDownloadError", "sysDownloadError",
  function(_, err, path)
    if path ~= mygame._mdwDownload then return end
    mygame._mdwDownload = nil
    cecho(string.format("\n<red>[%s]<reset> Could not download MDW (%s) - install it by hand: %s\n",
      mygame.packageName, tostring(err), mygame.mdwUrl))
  end)

-- Run when this package installs (one tick later: never re-enter Mudlet's
-- installer from inside its own event) and on every profile load (MDW may
-- have been removed by hand, or this package's update raised the minimum).
-- Never call ensureMdw at script-load time: MDW may not have loaded yet.
registerNamedEventHandler(mygame.packageName, "mdwBootstrapInstall", "sysInstallPackage",
  function(_, name)
    if name == mygame.packageName then tempTimer(0, mygame.ensureMdw) end
  end)
registerNamedEventHandler(mygame.packageName, "mdwBootstrapLoad", "sysLoadEvent",
  function() mygame.ensureMdw() end)
```

This composes with the rest of the contract rather than replacing it. Your
seeds (`mdw.onReady`, `mdw.gameConfig`, `mdw.gamePackages`) are already in
place when MDW's install runs `setup`, so MDW builds your UI by itself -
there is nothing to "activate" afterwards. A player who already has a newer
MDW than your minimum is left alone. A player with an older one keeps a
working UI until the new file is on disk, and MDW's own uninstall/install
path preserves the layout across the swap. Keep the `mdw.version` gate in
your `onReady` callback as the fallback for a bootstrap that could not
complete (no network, a Mudlet older than 4.14), and have it say that MDW is
being fetched rather than asking the player to update it by hand. Updating
your own package stays your package's business (see the uninstall reaper
above, and `mdw.swapPackage` below); the bootstrap only acts again when a new
release of yours raises the minimum.

### Updating Your Own Package

```lua
local ok, why = mdw.swapPackage("MyGameUI", downloadedFile)
if not ok then
  -- known immediately, and MDW is still here to say it
  cecho("<red>Update failed: " .. why .. "\n")
elseif why then
  -- "retrying" or "queued": Mudlet is saving the profile, and the new copy
  -- announces itself on sysInstallPackage once it lands
end
```

A package cannot reliably swap **itself**. The code running the swap lives
inside the thing being uninstalled, so it cannot check the result and cannot
report a failure - and Mudlet will ACCEPT an install offered before the
uninstall has finished and then silently ignore it, leaving the player with no
package and nothing said. The usual workaround is `uninstallPackage(name)`
followed by `tempTimer(1, ...)` and hope, with a watchdog to notice when hope
was misplaced.

MDW is not the package being removed, so it can do both halves back to back
and hand back what Mudlet actually reported. Verifying the file is still yours
- only you know what a valid build of your package looks like - and MDW
refuses to swap itself, since that is the very self-swap this avoids. Your
package moves MDW; MDW moves your package. Neither ever has to move itself.

One thing stops the two halves happening at once. Mudlet refuses every
uninstall while it saves the profile, and Mudlet 5 queues every install behind
the save - and installing or removing a package is what starts one, so a swap
made a second after installing MDW lands in it. `swapPackage` checks Mudlet's
package list instead of trusting either call: a refused uninstall is retried
after 1, 2, 4 and 8 seconds, and a queued install lands when the save ends. It
returns `true` plus `"retrying"` or `"queued"` for those, and the new copy
announces itself on `sysInstallPackage` as usual. A retry that still fails is
reported by MDW, with the path of the file to install by hand.

Everything the uninstall reaper does still applies: your creations are reaped
by ownership stamp inside the uninstall, and your reinstall re-seeds its
registrations and late-joins as usual.

MDW also re-runs your `onReady` when Mudlet reports your package installed -
on `sysInstallPackage`, whether the install came from `swapPackage` or from a
player installing your package by hand. That is not belt-and-braces: the old
copy and the new one share an ownership stamp, so removal bookkeeping that
lands *after* the install reaps the new copy's widgets, and a package can come
back with its prompt bar and nothing else. Your `onReady` is idempotent anyway
(MDW re-runs it on every setup), so this repairs a half-built UI and costs
nothing when there is none.

It happens on the EVENT, not at the end of the swap: at that point Mudlet has
not necessarily finished, your scripts may not have re-seeded their
registration, and there would be nothing to run. Nothing here is timed.

### Scripted Control

Everything the header menus and the mouse can do, a script can do by name -
so a game package can offer keyboard commands (`ui show quests`), hotkeys, or
an accessible text interface over the same layout. These functions are plain
set-semantics: they apply a change and return `ok, code[, detail]`, never
echoing anything themselves, so your package owns every word the player sees.
`code` is one of `"ok"`, `"already"`, `"unknown_widget"`, `"sidebar_hidden"`
(detail = the side), `"fill"`, `"alone"`, `"same"`, `"target_hidden"`,
`"unsupported"`, `"invalid"`.

| Function | Does |
|----------|------|
| `mdw.findWidget(query)` | Resolve a typed name: exact name, exact title, then unique prefix (case, spaces, and underscores ignored). Returns `widget` or `nil, candidates` |
| `mdw.widgetConsole(name)` | The live MiniConsole behind a name (a group's active member, a tabbed widget's active tab) |
| `mdw.showWidget(name)` | Reveal and front a widget, putting it BACK where it was - its old group, else the end of its old dock |
| `mdw.hideWidget(name)` | Close its tab (siblings stay) or hide a lone group |
| `mdw.focusWidget(name)` | Show it and raise its group above other floats |
| `mdw.floatWidget(name, opts)` | Give it its own group, floating. Centred by default; `opts.anchor` (`"topleft"`, `"topright"`, `"bottomleft"`, `"bottomright"`, `"center"`) places it in a corner of the main console area instead, `opts.margin` px from the edges (`cfg.floatMargin`, 10). An anchor moves a group that is already floating, where a bare call reports `"already"` |
| `mdw.dockWidget(name, side, position)` | Its own group docked left/right, at the `"top"` or (default) bottom |
| `mdw.groupWidget(name, targetName)` | Add it to another widget's group as a tab, fronted |
| `mdw.ungroupWidget(name)` | Pull it out into its own group, directly below the old one |
| `mdw.setSidebarVisible(side, on)` / `mdw.setPromptBarVisible(on)` | Chrome visibility by value |
| `mdw.setInputBarVisible(on)` / `mdw.isInputBarVisible()` | The input bar by value (see [The Input Bar](#the-input-bar)); `"unsupported"` on a Mudlet that cannot place its input line, `"disabled"` when the UI was built without the bar (no game asked for it, or not yet) |
| `mdw.setDockWidth(side, px)` / `mdw.setWidgetHeight(name, px)` | Sizes by value (clamped like the drags; returns the applied size) |
| `mdw.setMainFontSize`, `setMenuFontSize`, `setWidgetHeaderFontSize`, `setPromptFontSize`, `setWidgetFontSize(name, size)` | Absolute font sizes; each returns the applied size. `mdw.getFontSizes()` reports them all |
| `mdw.setFontFamily(name)` / `mdw.getFontFamily()` | The font family every MDW surface renders in, validated against the fonts Mudlet has loaded - an unknown name is refused with `"invalid"` (detail = the name) instead of applied. Persisted in the layout. `mdw.getFontFamily()` returns `preferred, effective` (they differ only while a preferred font is not installed) |
| `mdw.scrollWidget(name, action, lines)` | `"up"`/`"down"` by `lines` (default 10), `"top"`, `"bottom"`. Needs Mudlet 4.17+, else `"unsupported"` |
| `mdw.widgetText(name)` | The widget's current text as plain lines, for reading it aloud or echoing it elsewhere |
| `mdw.describeLayout()` | The whole layout as plain data: sidebars, prompt bar, input bar (`available`, `visible`, `height`), theme, fonts, both docks' rows and occupants, floating groups, and hidden widgets with a reason (`closed`, `group_hidden`, `sidebar_hidden`) |
| `mdw.addMenuItem(spec)` / `mdw.removeMenuItem(id)` | Rows your package contributes to the gear dropdown (`"ok"`, `"replaced"`, `"unknown_item"`, `"invalid"`). `mdw.menuItems()` lists them as `{ id, label, checked, owner }`, getters resolved |
| `mdw.addHeaderMenu(spec)` / `mdw.removeHeaderMenu(id)` | A dropdown of your own in the header bar (`"ok"`, `"replaced"`, `"unknown_menu"`, `"invalid"`). `mdw.headerMenus()` lists them as `{ id, title, owner }` |
| `mdw.setHeaderStatus(spec)` / `mdw.headerStatusColumns()` | One line of your own text in the header after the menu buttons, `{ left, center, right }` as `decho` strings, `nil` clears (`"ok"`, `"invalid"`; see [Your Status in the Header Bar](#your-status-in-the-header-bar)). `headerStatusColumns()` is the columns open for all its parts together at the menu font, 0 with no header |
| `mdw.resetLayout(opts)` | Delete the saved layout, restore `mdw.layoutDefaults`, and rebuild. `opts.keepGameSettings` (default true) preserves `mdw.gameSettings` |

```lua
-- "show quests" from your own alias, in your own words
local widget, candidates = mdw.findWidget("que")
if not widget then
  echo(#candidates > 0 and ("Did you mean: " .. table.concat(candidates, ", ") .. "\n")
    or "No such widget.\n")
  return
end
local ok, code, detail = mdw.showWidget(widget.name)
if not ok and code == "sidebar_hidden" then
  echo("The " .. detail .. " sidebar is off.\n")
end
```

A script opens and closes MDW's own menus with `mdw.toggleMenu(key)`,
`mdw.showMenu(key)` and `mdw.hideMenu(key)`, where `key` is `"admin"` (the
gear) or one of its flyouts, `"sidebars"`, `"widgets"`, `"layout"` (Font
Size) or `"theme"`, and closes every menu with `mdw.closeAllMenus()`. They
return nothing. `toggleMenu` behaves like a click: opening a menu closes
every other one except the gear behind a flyout, and closing a flyout leaves
the gear open. `showMenu` on a flyout opens the gear with it and closes any
other flyout, and `hideMenu` on the gear closes its flyout too.

## Documentation

For detailed API reference and guides, see the **[wiki](https://github.com/MorquinDevlar/mdw/wiki)**:

| Page | Description |
|------|-------------|
| **[Getting Started](https://github.com/MorquinDevlar/mdw/wiki/Getting-Started)** | Installing, the integration contract for your own scripts and game packages, configuring MDW, branding, chrome bars, bootstrapping MDW from a game package |
| **[Widget Options](https://github.com/MorquinDevlar/mdw/wiki/Widget-Options)** | Constructor options, overflow modes, and callbacks |
| **[Widget Methods](https://github.com/MorquinDevlar/mdw/wiki/Widget-Methods)** | Display, docking, visibility, appearance, size/position, and class methods |
| **[Tabbed Widgets](https://github.com/MorquinDevlar/mdw/wiki/Tabbed-Widgets)** | Creating tabbed widgets, tab management, and the "All" tab feature |
| **[Grouped Widgets](https://github.com/MorquinDevlar/mdw/wiki/Grouped-Widgets)** | Combining separate widgets into a shared tabbed group by dragging |
| **[Widget Rows](https://github.com/MorquinDevlar/mdw/wiki/Widget-Rows)** | Gauge and text rows rendered at the top of a widget, plus per-widget settings buttons |
| **[Context Menus](https://github.com/MorquinDevlar/mdw/wiki/Context-Menus)** | At-cursor action menus and checkbox settings menus |
| **[Drag and Drop](https://github.com/MorquinDevlar/mdw/wiki/Drag-and-Drop)** | Drop zones, side-by-side docking, floating widgets, and resizing |
| **[Prompt Bar](https://github.com/MorquinDevlar/mdw/wiki/Prompt-Bar)** | Prompt bar API, multi-line prompts, the gauge row, and the settings button |
| **[GMCP Integration](https://github.com/MorquinDevlar/mdw/wiki/GMCP-Integration)** | Communication channels, character vitals, and integration tips |
| **[Configuration](https://github.com/MorquinDevlar/mdw/wiki/Configuration)** | All configuration options and customization |
| **[Header Menus](https://github.com/MorquinDevlar/mdw/wiki/Header-Menus)** | The gear menu and its Sidebars, Widgets, Font Size, and Theme flyouts |
| **[Layout Persistence](https://github.com/MorquinDevlar/mdw/wiki/Layout-Persistence)** | What's saved (including game settings), when it saves, and the Layout API |
| **[Scripted Control](https://github.com/MorquinDevlar/mdw/wiki/Scripted-Control)** | Driving the layout by name: show/hide/dock/group, sizes, fonts, describe and reset |
| **[Debugging](https://github.com/MorquinDevlar/mdw/wiki/Debugging)** | Debug mode, diagnostic tools, and rebuilding |

## Example Widgets

MDW comes with example widgets to demonstrate its features. These are created automatically when the package loads:

| Widget | Dock | Description |
|--------|------|-------------|
| **Items** | Left | Simple text widget showing echo methods |
| **Affects** | Left | Example status effects display |
| **Map** | Right | Widget with embedded Mudlet mapper |
| **Comm** | Right | Tabbed widget with All/Room/Tell/Chat/Group tabs |

The examples also include:
- **Prompt Bar**: Displays your MUD's prompt (captured via trigger)
- **MDW_PromptCapture Trigger**: Automatically captures prompts and displays them in the prompt bar

### Disabling Examples

To disable the example widgets, set this flag from your own script:

```lua
mdw = mdw or {}
mdw.loadExamples = false
```

The flag is read when the UI is built (at setup time), not when scripts load, so
it works regardless of load order - and because it lives in your own script, it
survives re-downloading or updating the package. Leave it unset (or `true`) to
keep the examples.

## Building from Source

Requires [Muddler](https://github.com/demonnic/muddler) to build:

```bash
muddle
```

The built package will be in `./build/`.

### Releasing

`tools/release.sh X.Y.Z` cuts a release: it bumps `mfile` and `mdw.version`,
runs the smoke suite, luacheck, and muddle, commits "Release X.Y.Z", tags
`vX.Y.Z`, publishes the GitHub release with `build/MDW.mpackage` attached,
and pushes the wiki clone if it is ahead. Release notes come from the
`## Unreleased` section of `CHANGELOG.md`, so add entries there as work
lands. MDW has no update mechanism of its own: game packages pin a release
and install it themselves (see Bootstrapping MDW from Your Package above).
Day to day, the `/commit` Claude Code command (`.claude/commands/commit.md`)
keeps `## Unreleased` current and can hand off to the release script.

## Credits

- This project grew out of conversations with [MentalThinking](https://github.com/MentalThinking)
- Inspired by [Demonnic's MDK](https://github.com/demonnic/MDK) and [Edru's AdjustableTabWindow ](https://github.com/Edru2/AdjustableTabWindow)
- Built for [Mudlet](https://www.mudlet.org/)

## License

MIT License - feel free to use and modify for your own projects.
