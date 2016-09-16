> Create a `label_style` prototype using a concise stylesheet [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)

## Syntax

```lua
local proto = style.label '<Name>' {<Settings>}
```

Where:
* **`proto`** = Compiled Factorio style prototype (Table)
* **`<Name>`** = Name of stylesheet (String)
* **`<Settings>`** = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

### \<Settings>

The `<Settings>` table can contain the following properties (all are optional):

* **`align`** ([`'<Alignment>'`](Types#alignment)) - caption alignment (default: `left`)
* **`color`** ([`<Color>`](Types#color)) - caption color (default: `#FFFF` = solid white)
* **`font`** ([`'<Prototype>'`](Types#prototype)) - caption font (default: `default`)
* **`inherit`** ([`'<Prototype>'`](Types#prototype)) - inherit properties form parent prototype (default: `label_style`)
* **`minSize`** ([`<Size>`](Types#size)) - minimum size (default: `{0,0}`)
* **`maxSize`** ([`<Size>`](Types#size)) - maximum size (default: `nil` = stretch to fit caption)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{0,0,0,0}`)
* **`scalable`** ([`Boolean`](Types#boolean)) - resize element when game window resized? (default: `false`) [v0.0.7+](https://github.com/aubergine10/Style/releases/tag/v0.0.7)
* **`size`** ([`<Size>`](Types#size)) - fixed size (default: `nil` = stretch to fit caption)
* **`visible`** ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

## Examples

Define a simple label style with centred red text in the default semibold font:

```lua
style.label 'centred-red-semibold' {
  align = 'center';
  color = '#F00'; -- shortform requires v0.0.6+
  font  = 'default-semibold';
}
```

In the example above, the `align` property would have no effect because the label will just stretch to fit the caption text. It only takes effect if the label width is bigger than text width, so you'd probably want to set `minSize` (recommended) or `size` property:

```lua
style.label 'centred-red-semibold' {
  align = 'center';
  color = '#F00';
  font  = 'default-semibold';
  minSize = { 200, 20 }; -- 200px wide, 20px high; will stretch if text is bigger
}
```