> Create a `table_style` prototype using a concise stylesheet [v0.0.6+](https://github.com/aubergine10/Style/releases/tag/v0.0.6)

## Syntax

```lua
local proto = style.table '<Name>' {<Settings>}
```

Where:
* **`proto`** = Compiled Factorio style prototype (Table)
* **`<Name>`** = Name of stylesheet (String)
* **`<Settings>`** = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

### \<Settings>

The `<Settings>` table can contain the following properties (all are optional):

* **`cellPadding`** ([`<Number>`](Types#number)) - padding between cells (default: `0`)
* **`col`** ([`<Col>`](#row)) - column settings
* **`inherit`** ([`'<Prototype>'`](Types#prototype)) - inherit properties form parent prototype (default: `table_style`)
* **`minSize`** ([`<Size>`](Types#size)) - minimum size (default: `nil`)
* **`maxSize`** ([`<Size>`](Types#size)) - maximum size (default: `nil`)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{0,0,0,0}`)
* **`row`** ([`<Row>`](#row)) - row settings
* **`scalable`** ([`Boolean`](Types#boolean)) - resize element when game window resized? (default: `true`) [v0.0.7+](https://github.com/aubergine10/Style/releases/tag/v0.0.7)
* **`size`** ([`<Size>`](Types#size)) - fixed size (default: `nil`)
* **`spacing`** ([`<Spacing>`](Types#spacing)) - spacing between rows and cols (default: `{5,5}`)
* **`visible`** ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

> Note: The `cellPadding` property needs further investigation to determine: _what exactly does it do?_

### \<Row>

The `<Row>` settings table can contain the following properties (all are optional):

* **`background`** ([`<Image>`](Types#image)) - background image _for odd-numbered rows_ (default: `image.none`)
  * Supported formats: [`image.none`](image.none), [`image.composite`](image.composite), [`image.monolith`](image.monolith)
* **hovered** ([`<Color>`](Types#color)) - highlight hovered rows? (default: `nil` = no hover highlight)
* **selected** ([`<Color>`](Types#color)) - highlight selected rows? (default: `nil` = no select highlight)

> Note: There doesn't appear to be any way for mods to mark a row as selected, and as such the `selected` property is of no use to mods.

### \<Col>

The `<Col>` settings table can contain the following properties (all are optional):

* **`descending`** ([`<Image>`](Types#image)) - image depicting columns sorted in descending order (default: `image.none`)
  * Supported formats: [`image.none`](image.none), [`image.composite`](image.composite), [`image.monolith`](image.monolith)
* **`background`** ([`<Image>`](Types#image)) - background image for all columns (default: `image.none`)
  * Supported formats: [`image.none`](image.none), [`image.composite`](image.composite), [`image.monolith`](image.monolith)
* **`ascending`** ([`<Image>`](Types#image)) - image depicting columns sorted in ascending order (default: `image.none`)
  * Supported formats: [`image.none`](image.none), [`image.composite`](image.composite), [`image.monolith`](image.monolith)

> Note: There is currently no way for mods to define table header rows, and thus no way for mods to use the `ascending` and `descending` properties. Instead you have to manually create a header row and use buttons and custom sort routines, [like this](https://github.com/Helfima/helmod/issues/11).

## Examples

Insufficient will power to write examples at moment, sorry.