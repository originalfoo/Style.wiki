> Define base path for sound assets defined in your style sheets [v0.0.3+](https://github.com/aubergine10/Style/releases/tag/v0.0.3)  
>  
> Affects all files processed by the [sound API](sound API), except filenames which start with `__` (double underscore) as that usually indicates a fully specified path.

## Syntax

Set the base path (always do this at the start of your `data.lua`):

```lua
sound.path = '__<ModName>__/<Path>'
```

Where:

* `<ModName>` (String) - name of your mod as defined in its `info.json` file
* `<Path>` (String) - optional path, eg. to a `/sounds` folder.

Clearing the path (always do this at the end of your `data.lua`):

```lua
sound.path = nil
```

## Examples

Define a path to your sounds folder:

```lua
-- always set the path, even if you don't plan on using it
-- (in which case just set it to nil)
sound.path = '__MyAwesoneMod__/sounds'

local noise = sound.effect 'gui-click.ogg'
-- path treated as: '__MyAwesoneMod__/sounds/gui-click.ogg'

sound.path = nil -- clear the path
```

Using a custom path for a specific asset:

```lua
sound.path = '__MyAwesoneMod__/sounds'

local noise = sound.effect '__SomeMod__/audio/gui-click.ogg'
-- path treated as: '__SomeMod__/audio-/gui-click.ogg'

sound.path = nil -- clear the path
```

Because a full path is specified, it won't be prefixed with `sound.path`.