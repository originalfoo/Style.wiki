> Define keyboard shortcuts that trigger custom events

## Syntax

```lua
shortcut '<Keys>' {
  event = '<EventName>';
  scope = '<Scope>';
}
```

Where:

* `<Keys>` (`<String>`) = the keyboard shortcut, eg. `'Alt + R'` (automatically converted to uppercase)
* `<EventName>` (`<String>`) = the event to trigger when the shortcut `<Keys>` are pressed
* `<Scope>` (`<String>`) = the scope of the event

### Keys

> There's currently no published list of allowed keys or valid combinations, so information here could be incorrect or missing.

Shortcut keys are in the form: `<modifier(s)> + <key>`, where `<modifiers>` are optional and can be one (or more, separated by ` + `) of:

* `ALT`
* `CONTROL`
* `SHIFT`

> It is possible for the shortcut keys to be displayed in a localised string (for example a caption or tooltip on a GUI element). For more information, see [this forum topic](https://forums.factorio.com/viewtopic.php?p=200995#p200995).

### Event name

Shortcut-triggered events are referenced by name, not integer. To add an event handler in your `control.lua`, use:

```lua
script.on_event( '<EventName>', '<HandlerFunction>' )
```

The `<HandlerFunction>` should be like any other event handler, it accepts a single `event` parameter which is a table containing at least one property `tick` (the `game.tick` of when the shortcut keys were pressed).

> Other `event` table properties have not yet been investigated. If you're bored, do some digging and let me know what you find!

### Scope

The scope defines what (your mod, other mods, the game?) can receive the event:

* `global` (default) - anything can receive the event (`consume = 'none'`)
* `self` - only your mod can receive the event (`consume = 'all'`)
* `self + game` - your mod and the game (but not other mods) can receive the event (`consume = 'script'`)
  * Only applies if your mod is the first to register the shortcut keys, otherwise...?
* `self + mods` - your mod and other mods (but not the game) can receive the event (`consume = 'game'`)

> If you prefer to think in terms of `consuming` (like the Factorio API), you can use the `consume` property instead of `scope` - applicable options are shown above.

### Customising shortcuts

Players can customise keyboard shortcuts via `Options Menu > Keyboard > Mods tab`.

The `<EventName>` is used as the locale key; to provide translations for it you'll need to add a locale string, for example in `locale/en/shortcuts.cfg`:

```
[control]
<EventName> = <LocalisedString>
```

## Example

Define a shortcut (in `data.lua` or a script it requires):

```lua
shortcut 'Shift + Control + P` {
  event = 'my-event-name';
  scope = 'self + mods'; -- my mod, other mods, not game
}
```

Define locale string (in `locale/en/shortcuts.cfg`):

```
[control]
my-event-name = Test shortcut
```

Listen to the event (in `control.lua` or a script it requires):

```lua
script.on_event( 'my-event-name', function( event )
  game.players[event.player_index].print( 'Test event was triggered' )
end )
```