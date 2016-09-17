> The APIs provided by this mod make it much easier to define style prototypes for your LuaGuiElement types, and also simplify creation of keyboard shortcuts.

## Quick Start

To enable the APIs, simply mark the mod as a dependency in your mods' **`info.json`**, for example (change version numbers as applicable):

```json
  "dependencies": ["Style >= 0.0.6"],
```

### Globals automatically defined

When Style mod loads, it automatically puts its APIs in the global (`_G`) scope so you can immediately start using them:

* **[`style`](style API)** - define `*_style` prototypes [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)
* **[`image`](image API)** - create image descriptor tables [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)
* **[`sound`](sound API)** - create sound descriptor tables [v0.0.3+](https://github.com/aubergine10/Style/releases/tag/v0.0.3)
* **[`shortcut`](shortcut API)** - define `custom-input` prototypes [v0.0.4+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)

This works because all data scripts run in a shared Lua environment (they aren't sandboxed), so any globals defined by one script are available to all subsequent scripts.

> **Note: Do not use in `control.lua`**  
> These APIs are for prototyping, they don't exist and won't work in `control.lua`.

### Defining styles

You're now ready to start defining styles in your `data.lua` and `data-final-fixes.lua`, for example:

```lua
-- /prototypes/styles.lua
style.label 'red-label'   { color = '#F00' }
style.label 'green-label' { color = '#0F0' }
```

If you're new to Lua and wondering how that syntax works, it's semantic sugar for this:

```lua
-- verbose syntax version of above
style.label(  'red-label'  )( { color = '#F00' } )
style.label( 'green-label' )( { color = '#0F0' } )
```

So, `style.label` is a function that accepts a single parameter (name of the label). It returns another function which accepts a single parameter (settings table). In Lua, if you have a function that takes a single parameter, and that parameter is either a string _literal_ or a table _literal_, you don't need the `()` parentheses.

The verbose syntax is useful if you want to programmatically generate styles, for example in a loop:

```lua
local labels = {
 [ 'red' ] = '#F00',
 ['green'] = '#0F0'
}

for name, hex in pairs( labels ) do
  style.label( name..'-label' ) { color = hex }
end
```

### Applying the styles

When displaying GUI elements in-game, set styles as follows:

```lua
-- define style when creating?
local theLabel = somePlayer.gui.top.add {
  type = 'label',
  style = 'red-label', --> your style
  caption = 'Hello World!'
}

-- change style of existing element?
theLabel.style = 'green-label'
```

## Feedback

Please leave feedback to let me know of any bugs, improvements or anything else in the [issue tracker](https://github.com/aubergine10/Style/issues).

## Future plans

As well as extending the 3 existing APIs (see their wiki pages for plans), I also want to extend the Factorio `color` function to add new features such as HSL support and color wheel functionality (complement colors, etc).