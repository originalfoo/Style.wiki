> Create a `flow_style` prototype using a concise stylesheet [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)

## Syntax

```lua
local proto = style.flow '<Name>' {<Settings>}
```

Where:
* **`proto`** = Compiled Factorio style prototype (Table)
* **`<Name>`** = Name of stylesheet (String)
* **`<Settings>`** = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

### \<Settings>

The `<Settings>` table can contain the following properties (all are optional):

* **`autoSize`** ([`<AutoSize>`](Types#autosize)) - consistent child width or height (default: `{false,false}`)
* **`inherit`** ([`'<Prototype>'`](Types#prototype)) - inherit properties form parent prototype (default: `flow_style`)
* **`minSize`** ([`<Size>`](Types#size)) - minimum size (default: `{0,0}`)
* **`maxOnRow`** ([`Number`](Types#number)) - maximum child elements per row (default: `0`)
* **`maxSize`** ([`<Size>`](Types#size)) - maximum size (default: `nil` = stretch to fit caption)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{0,0,0,0}`)
* **`scalable`** ([`Boolean`](Types#boolean)) - resize element when game window resized? (default: `true`) [v0.0.7+](https://github.com/aubergine10/Style/releases/tag/v0.0.7)
* **`size`** ([`<Size>`](Types#size)) - fixed size (default: `nil` = stretch to fit caption)
* **`spacing`** ([`<Spacing>`](Types#spacing)) - spacing between child elements (default: `{8,8}`)
* **`visible`** ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

> Note: The `maxOnRow` property doesn't seem to have any effect.

## Examples

Define a simple flow style with no spacing:

```lua
style.flow 'unspaced-flow' {
  spacing: 0;
}
```