> Create a `label-style` prototype with a concise stylesheet

## Syntax

The settings table and all properties within it are optional (defaults shown in comments)...

```lua
local proto = style.label 'prototype-name' {
  extends = <Prototype>; --> 'label_style'
  visible = <Boolean>; --> true
  size    = <Size>; --> nil = stretch to fit contents
  minSize = <Size>; --> {0,0}
  maxSize = <Size>; --> nil = stretch to fit contents
  padding = <Padding>; --> {0,0,0,0}
  align   = <Alignment>; --> 'left'
  font    = <Prototype>; --> 'default'
  color   = <Color>; --> '#FFF' (white)
}
```

For details of value types, see [Value Types](Value Types) and [Array Parser](Array Parser).

## Example

```lua
style.label 'centered-red-semibold' {
  align = 'center';
  color = color '#F00';
  font  = 'default-semibold';
}
```