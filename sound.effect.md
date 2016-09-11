> Define one or more sound effects, with same volume and preload state, for your stylesheets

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

Define multiple sound files as an array of `'<FileName>'`:

```lua
<SoundProperty> = sound.effect { '<FileName>', '<FileName>', ... }
-- game will choose one at random each time effect is played
```

Set same volume and preload state for each filename in a list:


```lua
<SoundProperty> = sound.effect( {<FileNamesArray>}, <Volume>, <Preload> )
```

## Examples

In many cases you'll want to override the `style.path` (which is usually pointing at a graphics folder, not your sound folder):

```lua
style.path = '__MyAwesoneMod__/graphics'

local clickSound = sound.effect '__MyAwesomeMod__/sound/gui-click.ogg'
-- path treated as: '__MyAwesomeMod__/sound/gui-click.ogg'

style.path = nil -- clear the path
```

You can use any sound from any other mod (make sure your mod specifies the other mod as dependency in `info.json` though!), for example:

```lua
-- use the 'gui-click.ogg' sound from the
-- 'core' mod that's bundled with Factorio
local clickSound = sound.effect '__core__/sound/gui-click.ogg'
```

See [style API](style API) to locate style prototypes (buttons, checkboxes, etc) which have properties that accept sound objects.