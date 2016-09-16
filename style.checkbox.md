> Create a `checkbox_style` prototype using a concise stylesheet [v0.0.3+](https://github.com/aubergine10/Style/releases/tag/v0.0.3)

## Syntax

```lua
local proto = style.checkbox '<Name>' {<Settings>}
```

Where:
* **`proto`** = Compiled Factorio style prototype (Table)
* **`<Name>`** = Name of stylesheet (String)
* **`<Settings>`** = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

### \<Settings>

The `<Settings>` table can contain the following properties (all are optional):

* **`align`** ([`'<Alignment>'`](Types#alignment)) - caption alignment (default: `left`)
* **`clicked`** ([`{<State>}`](#states)) - mouse clicked state
* **`default`** ([`{<State>}`](#states)) - default state
* **`selected`** ([`{<State>}`](#states)) - selected state
* **`font`** ([`'<Prototype>'`](Types#prototype)) - caption font (default: `default`)
* **`hover`** ([`{<State>}`](#states)) - mouse hover state
* **`inherit`** ([`'<Prototype>'`](Types#prototype)) - inherit properties form parent prototype (default: `checkbox_style`)
* **`maxSize`** ([`<Size>`](Types#size)) - maximum size (default: `nil` = stretch to fit caption)
* **`minSize`** ([`<Size>`](Types#size)) - minimum size (default: `{0,0}`)
* **`padding`** ([`<Padding>`](Types#padding)) - internal padding (default: `{5,5,5,5}`)
* **`scalable`** ([`Boolean`](Types#boolean)) - resize element when game window resized? (default: `false`) [v0.0.7+](https://github.com/aubergine10/Style/releases/tag/v0.0.7)
* **`size`** ([`<Size>`](Types#size)) - fixed size (default: `nil` = stretch to fit caption)
* **`sound`** ([`<Sound>`](Types#sound)) - sound effect when clicked (default: `nil`)
  * Supported formats: [`sound.effect`](sound.effect), [`sound.random`](sound.random)
* **`visible`** ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

### \<State>

The checkbox has 3 interaction states which define the background for the empty checkbox:

* **`default`** - default state
* **`hover`** - mouse is over checkbox
* **`clicked`** - mouse is clicked on checkbox

> Note: Unlike buttons, checkboxes don't have a `disabled` state.

In addition, there is a value state which defines the "tick" image to overlay when the checkbox is selected:

* **`selected`** - checkbox is ticked

For each of these states, the following properties can be defined (all are optional):

* **`background`** ([`<Image>`](Types#image)) - background image (default: depends on state)
  * Supported formats: [`image.none`](image.none), [`image.raw`](image.raw)

> The default size of checkbox images is 16x16 pixels. It appears that only raw images can be used; further testing is required to determine if monolith and composite images can be used.

## Examples

Customise checkbox caption:

```lua
style.checkbox 'centred-red-semibold' {
  align = 'center';
  color = '#F00'; -- shortform requires v0.0.6+
  font  = 'default-semibold';
}
```

Define custom checkbox images, and left-click sound effect:

```lua
image.path = '__MyModName__/graphics/'
sound.path = '__core__/sounds/'

style.checkbox 'custom_checkbox' {
  default = {
    background = image.none; -- no image
  };
  hover = {
    background = image.raw 'checkbox.png' {
      pos = 0, size = 16
    };
  };
  clicked = {
    background = image.raw 'checkbox.png' {
      pos = {16,0}, size = 16
    };
  };
  selected = {
    background = image.raw 'checkbox.png' {
      pos = {32,0}, size = 16
    };
  };
  sound = sound.effect '__core__/sound/gui-click.ogg';
}
```