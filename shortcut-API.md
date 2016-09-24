> Define keyboard shortcuts that trigger custom events [v0.0.4+](https://github.com/aubergine10/Style/releases/tag/v0.0.4)

## Syntax

```lua
shortcut <Keys> {
  event = '<EventName>';
  scope = '<Scope>';
}
```

Where:

* **`<Keys>`** (`<String> | <Array(String)>`) = **mandatory,** the keyboard shortcut
  * Example: `'Alt + R'` (automatically converted to uppercase)
  * If you specify an array of keys (strings), then: [v0.0.6+](https://github.com/aubergine10/Style/releases/tag/v0.0.6)
    * the first one that isn't [already in use](shortcut.defined) will be chosen;
    * if they are all already in use, then the first element of the array will be chosen.
* **`<EventName>`** (`<String>`) = **mandatory,** the event to trigger when the shortcut `<Keys>` are pressed
* **`<Scope>`** (`<String>`) = optional, the scope of the event (default `global`, which equates to `consume = none`)

### \<Keys>

Shortcut keys are generally in the form: `<modifier(s)> + <key>`. A quick way to determine valid format is to go in to `Game Options` -> `Keyboard` and start changing shortcuts. What you see in there is also what can be used for the `<Keys>` setting of your shortcut (any spaces in key descriptions should be replaced by `_` underscore).

The `<modifiers>` are optional and can be one (or more, separated by ` + `) of:

* `Alt`
* `Control`
* `Shift`

Then `<key>` is generally just the relevant key symbol, but there are many others including...

* `Enter` - already used by vanilla game
* `Escape` - already used by vanilla game
* `F1` to `F12` - some keyboards only go up to `F10`, and `F12` is default [Steam screenshot key](http://imgur.com/QuGxI)
* `Pad_-` - numeric keypad `-`, already used by vanilla game
* `Pad_+` - numeric keypad `+`, already used by vanilla game
* `PrintScreen` - [doesn't work on some versions](https://forums.factorio.com/viewtopic.php?f=182&t=33222), and Macs don't have this key
* `Space` - already used by vanilla game
* `Tab` - avoid using `Alt` or `Control` modifiers with this key

And there are also "shortcuts" for [mouse interactions](https://forums.factorio.com/viewtopic.php?p=209419#p209419) (which can be used in conjunction with `<modifiers>` if desired):

* `Mouse_Button_1` - left click
* `Mouse_Button_2` - right click (can be cumbersome on trackpads/mousepads)
* `Mouse_Button_3` - middle click (some mice don't have middle click)
* `Mouse_Wheel_Up` - mouse wheel up (not tested)
* `Mouse_Wheel_Down` - mouse wheel down (not tested)

> It is possible for the shortcut keys to be displayed in a localised string (for example a caption or tooltip on a GUI element). For more information, see [this forum topic](https://forums.factorio.com/viewtopic.php?p=200995#p200995).

### \<Scope>

The `scope` setting defines what (your mod, other mods, the game?) can receive the event:

* **`global`** (default) - anything can receive the event (`consume = 'none'`)
* **`self`** - only your mod can receive the event (`consume = 'all'`)
* **`self + game`** - your mod and the game (but not other mods) can receive the event (`consume = 'script-only'`)
  * Only applies if your mod is the first to register the shortcut keys, otherwise... [it's complicated](https://forums.factorio.com/viewtopic.php?f=28&t=31221)
  * Using a preference list in the `<Keys>` setting helps avoid this problem
* **`self + mods`** - your mod and other mods (but not the game) can receive the event (`consume = 'game-only'`)

> If you prefer to think in terms of `consuming` (like the Factorio API), you can use the `consume` property instead of `scope` - applicable options are shown above.

## Event logging

To help track down issues with keyboard shortcuts, the `shortcut` API automatically logs all shortcuts, regardless of whether they were defined by the API or not. [v0.0.6+](https://github.com/aubergine10/Style/releases/tag/v0.0.6)

> Note: Shortcuts hard-coded in the base game are not logged as mods have no access to them.

For example, you might see something like this in your log file:

```
1.687 Loading mod FooBar 0.0.1 (data.lua)
1.693 Loading mod Earthquake 1.0.0 (data.lua)
1.695 Script shortcut.lua:27: Shortcut "SHIFT + E" triggers "SNAFU" (none)
1.695 Script shortcut.lua:27: Shortcut "SHIFT + E" triggers "earthquake" (none)*
```

An asterisk `*` at the end of the line indicates that the shortcut was defined with `shortcut` API, and will directly relate to the preceding mod in the log file (so the `"earthquake"` event is definitely from the `Earthquake` mod).

If there's no asterisk, then something else defined the shortcut (like the `"SNAFU"` event in the example above). Because non-API created events don't log themselves, they'll show up in the log some time later (a final check is performed during `data-final-fixes.lua`). In the example above, it's likely that the `"SNAFU"` event was defined by the `FooBar` mod.

The string in parentheses is the Factorio `consuming` setting of the `custom-input` prototype. See [Scope](#scope) to determine which scopes the values relate to.

## Examples

### Defining shortcuts

Define a shortcut (in `data.lua` or a script it requires):

```lua
shortcut 'Shift + Control + P' {
  event = 'my-event-name';
  scope = 'self + mods'; -- my mod, other mods, not game
}
```

The spacing around `+` is important for proper operation of the API.

You'll see an entry in the log file:

```
1.693 Loading mod YourMod 1.0.0 (data.lua)
1.695 Script shortcut.lua:27: Shortcut "SHIFT + CONTROL + P" triggers "my-event-name" (game-only)*
```

Or you can provide a list of keys, in order of preference (the API will choose first un-used keys from the list, otherwise it will use the first element of the list if they are all already in use):

```lua
-- choose first available keyboard shortcut, or failing that use the first choice
shortcut { 'Shift + Control + P', 'Alt + P', 'P' } {
  event = 'another-event';
  scope = 'self'; -- my mod, other mods, not game
}
```

If your mod defined both those events, your log file would show:

```
1.693 Loading mod YourMod 1.0.0 (data.lua)
1.695 Script shortcut.lua:27: Shortcut "SHIFT + CONTROL + P" triggers "my-event-name" (game-only)*
1.695 Script shortcut.lua:27: Shortcut "ALT + P" triggers "another-event" (all)*
```

### Locale strings

Players can customise keyboard shortcuts via `Options Menu > Keyboard > Mods tab`. The text shown on that tab is defined in a locale file, for example in `locale/en/shortcuts.cfg`, in the `[control]` section with a key of `<EventName>`:

```
[control]
<EventName> = <LocalisedString>
```

So you might have something like this:

```
[control]
my-event-name = Test shortcut
another-event = Another shortcut test
```

### Event handlers

Shortcut-triggered events are referenced by name, not integer. To add an event handler in your `control.lua`, use:

```lua
script.on_event( '<EventName>', <HandlerFunction> )
```

The `<HandlerFunction>` should be like any other event handler, it accepts a single `event` parameter which is a table containing at least two properties:

* **`tick`** (`<Number>`) - the `game.tick` at the time the event was triggered
* **`player_index`** (`<Number>`) - the id of the player who triggered the event
  * you can get full player object using `game.players[event.player_index]`

> Other `event` table properties have not yet been investigated. If you're bored, do some digging and let me know what you find!

An example event handler is shown below:

```lua
script.on_event( 'my-event-name', function( event )
  -- get full player object
  local player = game.players[event.player_index]
  -- print a message to their console
  player.print( 'Test event was triggered at '..tostring(event.tick) )
end )

script.on_event( 'another-event', function( event )
  -- get full player object
  local player = game.players[event.player_index]
  -- print a message to their console
  player.print( 'The other event was triggered at '..tostring(event.tick) )
end )
```