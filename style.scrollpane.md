> Create a `scroll_pane_style` prototype using a concise stylesheet [v0.0.2+](https://github.com/aubergine10/Style/releases/tag/v0.0.2)  
>  
> Essentially a flow element wrapped in scrollbars

## Syntax

```lua
local proto = style.scrollpane '<Name>' {<Settings>}
```

Where:
* **`proto`** = Compiled Factorio style prototype (Table)
* **`<Name>`** = Name of stylesheet (String)
* **`<Settings>`** = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

### \<Settings>

The `<Settings>` table can contain the following properties (all are optional):

* **`flow`** ([`{<Flow>}`](#flow)) - styling of the flow element
* **`inherit`** ([`'<Prototype>'`](Types#prototype)) - inherit properties form parent prototype (default: `flow_style`)
* **`minSize`** ([`<Size>`](Types#size)) - minimum size (default: `{0,0}`)
* **`maxSize`** ([`<Size>`](Types#size)) - maximum size (default: `nil` = stretch to fit caption)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{2,8,8,8}`)
* **`scalable`** ([`Boolean`](Types#boolean)) - resize element when game window resized? (default: `true`) [v0.0.7+](https://github.com/aubergine10/Style/releases/tag/v0.0.7)
* **`scrollbar`** ([`{<Scrollbar>}`](#scrollbar)) - styling of the scrollbars
* **`size`** ([`<Size>`](Types#size)) - fixed size (default: `nil` = stretch to fit caption)
* **`visible`** ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

### \<Flow>

The `<Flow>` settings table can contain the following properties (all are optional):

* **`autoSize`** ([`<AutoSize>`](Types#autosize)) - scale width to accommodate child elements, and/or scale height of child elements to be consistent (default: `{false,false}`)
* **`inherit`** ([`'<Prototype>'`](Types#prototype)) - inherit properties form parent prototype (default: `flow_style`)
* **`minSize`** ([`<Size>`](Types#size)) - minimum size (default: `{0,0}`)
* **`maxOnRow`** ([`Number`](Types#number)) - maximum child elements per row (default: `0`)
* **`maxSize`** ([`<Size>`](Types#size)) - maximum size (default: `nil` = stretch to fit caption)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{0,0,0,0}`)
* **`scalable`** ([`Boolean`](Types#boolean)) - resize element when game window resized? (default: `true`) [v0.0.7+](https://github.com/aubergine10/Style/releases/tag/v0.0.7)
* **`size`** ([`<Size>`](Types#size)) - fixed size (default: `nil` = stretch to fit caption)
* **`spacing`** ([`<Spacing>`](Types#spacing)) - horizontal and vertical spacing between child elements (default: `{8,8}`)
* **`visible`** ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

> Note: The `maxOnRow` property doesn't seem to have any effect.

### \<Scrollbar>

The `<Scrollbar>` settings table can contain the following properties (all are optional):

* **`spacing`** ([`<Spacing>`](Types#spacing)) - horizontal and vertical spacing of scrollbars (default: `{8,8}`)

> Note: There doesn't currently seem to be any way to define custom `scrollbar_style` or `slider_style` properties for a specific scroll pane style.

## Examples

Define a simple scroll pane style with no padding on any of its component parts:

```lua
style.scrollpane 'unpadded_pane' {
  padding = 0; -- scroll pane padding
  flow    = { padding = 0 }; -- flow padding
}
```

Set scrollbar spacing:

```lua
style.scrollpane 'scrollba_spacing' {
  scrollbar = { spacing = 2 } -- equivalent to: spacing = {2,2}
}
```