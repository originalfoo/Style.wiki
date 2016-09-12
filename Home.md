> The APIs provided by this mod make it much easier to define style prototypes for your LuaGuiElement types.

## Quick Start

To enable the APIs, simply mark the mod as a dependency in your mods' **`info.json`**, for example (change version numbers as applicable):

```json
  "dependencies": ["Style >= 0.0.3","base >= 0.14.3"],
```

### Globals automatically defined

Because all data definition scripts are run in a single, shared Lua environment, the mod automatically provides three global APIs ([`style`](style API), [`image`](image API) and [`sound`](sound API)) which you can start using in your `data.lua` and `data-final-fixes.lua` immediately.

> **Do not use in `control.lua`**  
> These APIs are for defining prototypes during data loading stage only.

### Set paths

The [image API](image API) and [sound API](sound API) both have a `.path` property that sets the default folder they look in for files; be sure to set the path if you're using either of these APIs...

```lua
-- in your "data.lua" and/or "data-final-fixes.lua" file(s):

image.path = '__MyModName__/graphics/'
sound.path = '__MyModName__/sounds/'

  -- your prototype scripts go here, for example:
  require 'prototypes.styles'

image.path, sound.path = nil, nil
```

### Defining styles

You're now ready to start defining styles:

```lua
-- in your prototype scripts, for example: /prototypes/styles.lua
style.label 'red-label' { color = color '#F00' }
style.label 'green-label' { color = color '#0F0' }
```

See [style API](style API), [image API](image API) and [sound API](sound API) for full documentation.

### Using the styles

Much later, when displaying GUI elements, use a style as follows:

```lua
local theLabel = somePlayer.gui.top.add {
  type = 'label',
  style = 'red-label', --> your style
  caption = 'Hello World!'
}

-- change to green?
theLabel.style = 'green-label'
```

## Feedback

Please leave feedback to let me know of any bugs, improvements or anything else in the [issue tracker](https://github.com/aubergine10/Style/issues).

## Future plans

As well as extending the 3 existing APIs (see their wiki pages for plans), I also want to extend the Factorio `color` function to add new features such as HSL support and color wheel functionality (complement colors, etc).