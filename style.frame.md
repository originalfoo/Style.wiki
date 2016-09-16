> Create a `frame_style` prototype using a concise stylesheet [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)

## Syntax

```lua
local proto = style.frame '<Name>' {<Settings>}
```

Where:
* **`proto`** = Compiled Factorio style prototype (Table)
* **`<Name>`** = Name of stylesheet (String)
* **`<Settings>`** = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

### \<Settings>

The `<Settings>` table can contain the following properties (all are optional):

* **`autoSize`** ([`<AutoSize>`](Types#autosize)) - scale width to accommodate child elements, and/or scale height of child elements to be consistent (default: `{false,false}`)
* **`background`** ([`<Image>`](Types#image)) - background image (default: grey background)
  * Supported formats: [`image.none`](image.none), [`image.composite`](image.composite), [`image.monolith`](image.monolith)
* **`flow`** ([`{<Flow>}`](#flow)) - styling of the frames' flow element
* **`inherit`** ([`'<Prototype>'`](Types#prototype)) - inherit properties form parent prototype (default: `frame_style`)
* **`minSize`** ([`<Size>`](Types#size)) - minimum size (default: `{0,0}`)
* **`maxSize`** ([`<Size>`](Types#size)) - maximum size (default: `nil` = stretch to fit caption)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{2,8,8,8}`)
* **`scalable`** ([`Boolean`](Types#boolean)) - resize element when game window resized? (default: `true`) [v0.0.7+](https://github.com/aubergine10/Style/releases/tag/v0.0.7)
* **`size`** ([`<Size>`](Types#size)) - fixed size (default: `nil` = stretch to fit caption)
* **`title`** ([`{<Title>}`](#title)) - styling of the frames' title (label) element
* **`visible`** ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

> Note: The `autoSize` property doesn't seem to have any effect; possibly not applicable to frame level (although some aspects of official API docs make this seem the case). Needs further testing.

### \<Flow>

The `<Flow>` settings table can contain the following properties (all are optional):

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

### \<Title>

The `<Title>` settings table can contain the following properties (all are optional):

* **`color`** ([`<Color>`](Types#color)) - caption color (default: `#FFFF` = solid white)
* **`font`** ([`'<Prototype>'`](Types#prototype)) - caption font (default: `default`)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{0,0,15,0}`)

> If no caption is set (when adding the frame to the GUI at runtime), the title element will be completely removed from the frame, so consider this when setting padding and sizes for the frame and its flow - they should work regardless of the presence of the title.

## Examples

Define a simple frame style with no padding on any of its component parts:

```lua
style.frame 'unpadded_frame' {
  padding = 0; -- frame padding
  title   = { padding = 0 }; -- title padding
  flow    = { padding = 0 }; -- flow padding
}
```

Setting background image, colors, etc:

```lua
style.frame 'customised_frame' {
  padding    = {0,6,3,0};
  autoSize   = true;
  background = image.composite 'toolbar.png' { corner = 3 };
  title      = { padding = 0, color = '#F00' };  -- shortform color requires v0.0.6+
  flow       = { padding = 0, spacing = 0, autoSize = true, maxOnRow = 0 };
}
```