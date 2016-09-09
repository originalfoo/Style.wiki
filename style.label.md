> Create a `label-style` prototype with a concise stylesheet

## Syntax

The settings table and all properties within it are optional (defaults shown in comments)...

```lua
local proto = style.label 'prototype-name' {
  extends    = Prototype; --> 'label_style'
  visible    = Boolean; --> true
  size       = Size; --> nil
  minSize    = Size; --> nil
  maxSize    = Size; --> nil
  padding    = Padding; --> {0,0,0,0}
  align      = Alignment; --> 'left'
  font       = Prototype; --> 'default'
  font_color = Color; --> '#FFF' (white)
}
```

