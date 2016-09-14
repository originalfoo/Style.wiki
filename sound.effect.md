> Define one or more sound effects, with same volume and preload state, for your stylesheets [v0.0.3+](https://github.com/aubergine10/Style/releases/tag/v0.0.3)

## Syntax

Define single sound effect with default volume (`1`) and preload state (`true`):

```lua
<SoundProperty> = sound.effect '<FileName>'
```

Where:

* `<SoundProperty>` (Property) = a style property that accepts `type = 'sound'` sound objects
* `<FileName>` (String) = file name or path (see [`style.path`](style.path) for full details)

Customise the volume and preload state:

```lua
<SoundProperty> = sound.effect( '<FileName>', <Volume>, <Preload> )
```

Where:

* `<Volume>` (Number) = volume to apply to `<FileName>` (default: `1.0` = normal volume)
* `<Preload>` (Boolean) = should file be pre-loaded? (default: `true`)

## Examples

In many cases you'll want to override the `style.path` (which is usually pointing at a graphics folder, not your sound folder):

```lua
sound.path = '__MyAwesoneMod__/sounds'

local clickSound = sound.effect 'gui-click.ogg'
-- path treated as: '__MyAwesomeMod__/sounds/gui-click.ogg'

sound.path = nil -- clear the path
```

You can sounds from other mods by specifying full path to file, for example:

```lua
-- use the 'gui-click.ogg' sound from the
-- 'core' mod that's bundled with Factorio
local clickSound = sound.effect '__core__/sound/gui-click.ogg'
```