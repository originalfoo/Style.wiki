> Define base path for file assets defined in your style sheets  
>  
> Affects all files processed by the [image API](image API) and [sound API](sound API), unless the filename starts with `__` (double underscore) as that usually indicates a fully specified path.  
> # DEPRECATED in v0.0.3  
> This feature is deprecated from v0.0.3 onwards, and will be removed prior to v1.0.0 release. Use [`image.path`](image.path) and [`sound.path`](sound.path) instead.

## Syntax

Set the base path (best done at the start of your `data.lua`):

```lua
style.path = '__<ModName>__/<Path>'
```

Where:

* `<ModName>` (String) - name of your mod as defined in its `info.json` file
* `<Path>` (String) - optional path, eg. to a `/graphics` folder.

Clearing the path (always do this at the end of your `data.lua`:

```lua
style.path = nil
```

## Examples

Define a path to your graphics folder:

```lua
style.path = '__MyAwesoneMod__/graphics'

local buttonImage = image.monolith 'buttons.png'
-- path treated as: '__MyAwesoneMod__/graphics/button.png'

style.path = nil -- clear the path
```

Using a custom path for a specific asset (most often when referring to vanilla sound assets in `core` mod):

```lua
style.path = '__MyAwesoneMod__/graphics'

local clickSound = sound.effect '__core__/sound/gui-click.ogg'
-- path treated as: '__core__/sound/gui-click.ogg'

style.path = nil -- clear the path
```

Because the sound file specifies a full path, it won't be prefixed with `style.path`.