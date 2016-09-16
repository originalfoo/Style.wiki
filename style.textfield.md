> Create a `textfield_style` prototype using a concise stylesheet [v0.0.5+](https://github.com/aubergine10/Style/releases/tag/v0.0.5)

## Syntax

```lua
local proto = style.textfield '<Name>' {<Settings>}
```

Where:
* **`proto`** = Compiled Factorio style prototype (Table)
* **`<Name>`** = Name of stylesheet (String)
* **`<Settings>`** = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

### \<Settings>

The `<Settings>` table can contain the following properties (all are optional):

* **`align`** ([`'<Alignment>'`](Types#alignment)) - caption alignment (default: `left`)
* **`background`** ([`<Image>`](Types#image)) - background image (default: grey background)
  * Supported formats: [`image.none`](image.none), [`image.composite`](image.composite), [`image.monolith`](image.monolith)
* **`color`** ([`<Color>`](Types#color)) - text color (default: `#0000` = solid black)
* **`font`** ([`'<Prototype>'`](Types#prototype)) - text font (default: `default`)
* **`highlight`** ([`<Color>`](Types#color)) - background color of highlighted (selected) text (default: `{r=0.66, g=0.7, b=0.83}`)
* **`inherit`** ([`'<Prototype>'`](Types#prototype)) - inherit properties form parent prototype (default: `textfield_style`)
* **`minSize`** ([`<Size>`](Types#size)) - minimum size (default: `{150,nil}`)
* **`maxSize`** ([`<Size>`](Types#size)) - maximum size (default: `{150,nil}`)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{0,3,0,2}`)
* **`scalable`** ([`Boolean`](Types#boolean)) - resize element when game window resized? (default: `false`) [v0.0.7+](https://github.com/aubergine10/Style/releases/tag/v0.0.7)
* **`size`** ([`<Size>`](Types#size)) - fixed size (default: `nil`)
* **`visible`** ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

## Examples

A simple textfield style:

```lua
style.textfield 'red-textfield' {
  color: '#F00';  -- shortform requires v0.0.6+
  highlight: '#FF0';
}
```

Setting background image, padding, etc:

```lua
image.path = '__MyModName__/graphics/'

style.textfield 'customised_textfield' {
  padding    = 1;
  background = image.composite 'textfield.png' { corner = 1 };
}
```