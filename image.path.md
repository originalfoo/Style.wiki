> Define base path for image assets defined in your style sheets [v0.0.3+](https://github.com/aubergine10/Style/releases/tag/v0.0.3)  
>  
> Affects all files processed by the [image API](image API), except filenames which start with `__` (double underscore) as that usually indicates a fully specified path.

## Syntax

Set the base path (always do this at the start of your `data.lua`):

```lua
image.path = '__<ModName>__/<Path>'
```

Where:

* **`<ModName>`** (String) - name of your mod as defined in its `info.json` file
* **`<Path>`** (String) - optional path, eg. to a `/graphics` folder.

Clearing the path (always do this at the end of your `data.lua`):

```lua
image.path = nil
```

## Examples

Define a path to your graphics folder:

```lua
-- always set the path, even if you don't plan on using it
-- (in which case just set it to nil)
image.path = '__MyAwesoneMod__/graphics'

local buttonImage = image.monolith 'buttons.png'
-- path treated as: '__MyAwesoneMod__/graphics/button.png'

image.path = nil -- clear the path
```

Using a custom path for a specific asset:

```lua
image.path = '__MyAwesoneMod__/graphics'

local buttonImage = image.monolith '__SomeMod__/img/buttons.png'
-- path treated as: '__SomeMod__/img/buttons.png'

image.path = nil -- clear the path
```

Because a full path is specified, it won't be prefixed with `image.path`.