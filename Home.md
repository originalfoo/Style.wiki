> The APIs provided by this mod make it much easier to define style prototypes for your LuaGuiElement types.

## Quick Start

To enable the APIs, simply mark the mod as a dependency in your mods' `info.json`, for example (change version numbers as applicable):

```
  "dependencies": ["Style >= 0.0.1","base >= 0.14.3"],
```

### Globals automatically defined

Because all data definition scripts are run in a single, shared Lua environment, as soon as the `Style` mod is loaded (which will be before your mod gets loaded, assuming you set the dependency correctly) it publishes three global APIs ([`style`](style API), [`image`](image API) and [`sound`](sound API)) that all subsequently loaded mods can use in their `data.lua` and `data-final-fixes.lua`.

> Do NOT use in/from `control.lua` - these APIs are for defining prototypes during data loading stage only.

### Always set the `style.path`

**Always** define the [`style.path`](style.path) (read the docs!) before using this mod in your scripts!

```lua
-- in your "data.lua" and/or "data-final-fixes.lua" file(s):

style.path = '__MyModName__/graphics/' -- see docs for details

-- your 'requires' or script goes here

style.path = nil -- always clear value at end
```

### Defining styles

You're then ready to start defining styles:

```lua
-- define a red lable
style.label 'red-label' { color = color '#f00' }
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