> The APIs provided by this mod make it much easier to define style prototypes for your LuaGuiElement types.

## Quick Start

To enable the APIs, simply mark the mod as a dependency in your mods' **`info.json`**, for example (change version numbers as applicable):

```json
  "dependencies": ["Style >= 0.0.1","base >= 0.14.3"],
```

### Globals automatically defined

Because all data definition scripts are run in a single, shared Lua environment, the mod automatically provides three global APIs ([`style`](style API), [`image`](image API) and [`sound`](sound API)) which you can start using in your `data.lua` and `data-final-fixes.lua` immediately.

> **Do not use in `control.lua`**  
> These APIs are for defining prototypes during data loading stage only.

### Always set the `style.path`

**Always** define the [`style.path`](style.path) (read those docs!), which is prefixed to image and sound filenames, before using the [image API](image API) or [sound API](sound API).

```lua
-- in your "data.lua" and/or "data-final-fixes.lua" file(s):

style.path = '__MyModName__/graphics/' -- see docs for details

  -- your 'requires' statements go here, example:
  require 'prototypes.styles'

style.path = nil -- clear path at end
```

> Note: You can override the path prefix on an asset by asset basis by specifying a full path in the filename, for example: `'__SomeModName__/sounds/gui-click.ogg'`.

### Defining styles

You're then ready to start defining styles (for example, in your `/prototypes/styles.lua` file):

```lua
-- define a red label
style.label 'red-label' { color = color '#F00' }
```

See [style API](style API), [image API](image API) and [sound API](sound API) for full documentation.

### Using the styles

Much later, when your `control.lua` is adding GUI elements to a players' screen, it can use the style as follows:

```lua
somePlayer.gui.top.add {
  type = 'label',
  style = 'red-label', --> your style
  caption = 'Hello World!'
}
```

## Feedback

Please leave feedback to let me know of any bugs, improvements or anything else in the [issue tracker](https://github.com/aubergine10/Style/issues).

## Future plans

As well as extending the 3 existing APIs (see their wiki pages for plans), I also want to extend the Factorio `color` function to add new features such as HSL support and color wheel functionality (complement colors, etc).