> Provide a list of sound effects and the game will choose one at random each time the effect is played.

## Syntax

```lua
<SoundProperty> = sound.random {
  sound.effect '<FileName>',
  sound.effect '<FileName>',
  -- etc...
};
```

Where:

* `<SoundProperty>` = style prototype property that accepts sounds
* `<FileName>` = name of sound file, with or without path (see [`sound.path`](sound.path) for details)
