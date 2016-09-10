> Create a `label-style` prototype with a concise stylesheet

## Syntax

```lua
local proto = style.label <Prototype> <Settings>
```

Where:
* `proto` = Compiled Factorio style prototype (Table)
* `<Prototype>` = Name of stylesheet (String)
* `<Settings>` = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

The `<Settings>` table can contain any of the following properties (all are optional, defaults shown in comments):

* `inherit` ([`<Prototype>`](Types#Prototype)) - inherit properties form parent prototype (default: `label_style`)
* `visible` ([`<Boolean>`](Types#Boolean)) - visible by default? (default: `true`)
* `size` ([`<Size>`](Types#Size)) - fixed size (default: `nil` = stretch to fit caption)
* `minSize` ([`<Size>`](Types#Size)) - minimum size (default: `{0,0}`)
* `maxSize` ([`<Size>`](Types#Size)) - maximum size (default: `nil` = stretch to fit caption)
* `padding` ([`<Padding>`](Types#Padding)) - internal padding (default: `{0,0,0,0}`)
* `align` ([`<Alignment>`](Types#Alignment)) - caption alignment (default: `left`)
* `font` ([`<Prototype>`](Types#Prototype)) - caption font (default: `default`)
* `color` ([`<Color>`](Types#Color)) - caption color (default: `#FFFF` = solid white)

## Example

Define a simple label style with centred red text in the default semibold font:

```lua
style.label 'centred-red-semibold' {
  align = 'center';
  color = color '#F00';
  font  = 'default-semibold';
}
```

In the example above, the `align` property would have no effect because the label will just stretch to fit the caption text. It only takes effect if the label width is bigger than text width, so you'd probably want to set `minSize` (recommended) or `size` property:

```lua
style.label 'centred-red-semibold' {
  align = 'center';
  color = color '#F00';
  font  = 'default-semibold';
  minSize = { 200, 20 }; -- 200px wide, 20px high; will stretch if text is bigger
}
```