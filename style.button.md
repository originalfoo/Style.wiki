> Create a `button-style` prototype with a concise stylesheet

## Syntax

```lua
local proto = style.button '<Name>' {<Settings>}
```

Where:
* `proto` = Compiled Factorio style prototype (Table)
* `<Name>` = Name of stylesheet (String)
* `<Settings>` = Stylesheet properties (Table)

> Note: The return value `proto` is just for convenience if you need to do manual adjustments to the Factorio style prototype table. Normally you won't need to do that so can just ignore it.

### Settings

The `<Settings>` table can contain the following properties (all are optional):

* `align` ([`<Alignment>`](Types#alignment)) - caption alignment (default: `center`)
* `clicked` ([`{<State>}`](#states)) - mouse clicked state
* `default` ([`{<State>}`](#states)) - default state
* `disabled` ([`{<State>}`](#states)) - disabled state
* `font` ([`<Prototype>`](Types#prototype)) - caption font (default: `default`)
* `hover` ([`{<State>}`](#states)) - mouse hover state
* `inherit` ([`<Prototype>`](Types#prototype)) - inherit properties form parent prototype (default: `button_style`)
* `line` ([`{<Line>}`](#line)) - line mode (default: `nil`)
* `maxSize` ([`<Size>`](Types#size)) - maximum size (default: `nil` = stretch to fit caption)
* `minSize` ([`<Size>`](Types#size)) - minimum size (default: `{0,0}`)
* `padding` ([`<Padding>`](Types#padding)) - internal padding (default: `{5,5,5,5}`)
* `pieColor` ([`<Color>`](Types#color)) - crafting progress pie chart color (default: `#FFFF` = solid white)
* `scalable` ([`<Boolean>`](Types#boolean)) - scale background? (default: `true`)
* `size` ([`<Size>`](Types#size)) - fixed size (default: `nil` = stretch to fit caption)
* `sound` ([`<Sound>`](Types#sound)) - sound effect when clicked (default: `nil`)
  * Supported formats: [`sound.effect`](sound.effect)
* `visible` ([`<Boolean>`](Types#boolean)) - visible by default? (default: `true`)

> Note: The `scalable` property does not seem to have any effect (or maybe it only applies to glyphs on glyph buttons?)

### States

The button has 4 interaction states:

* `default` - default button state
* `hover` - mouse is over button
* `clicked` - mouse is clicked on button
* `disabled` - button is disabled (user cannot interact with it)

For each of these states, the following properties can be defined (all are optional):

* `background` ([`<Image>`](Types#image)) - background image (default: depends on state)
  * Supported formats: [`image.none`](image.none), [`image.composite`](image.composite), [`image.monolith`](image.monolith)
* `color` ([`<Color>`](Types#color)) - caption color (default: depends on state)

### Line

Buttons also have a "line" feature, which is not yet fully investigated, with the following properties (all are optional):

* `color` ([`<Color>`](Types#color)) - line color (default: `nil`)
* `width` ([`<Number>`](Types#number)) - line width (default: `nil`)

> Based on the vanilla styles that use this feature, it seems that the "line" feature is mutually exclusive with all the other button features. So you either have a line button, or a button button?

## Examples

Define a simple button style with centred red text in the default semibold font:

```lua
style.button 'centred-red-semibold' {
  align = 'center';
  color = color '#F00';
  font  = 'default-semibold';
}
```

Define custom images for button states, and left-click sound effect (see also: [`style.path`](style.path), [image API](image API), [sound API](sound API)):

```lua
-- folder containing images (mandatory)
-- set to '' if you prefer not to use it
style.path = '__MyModName__/graphics/'

-- caption colors
local colors = {
  default  = color '#FF9F1BCC'; -- translucent factorio orange
  hover    = color '#000C'; -- translucent black
  clicked  = color '#EEEC'; -- translucent white(ish)
  disabled = color '#888C'; -- translucent dark grey
}

style.button 'custom_button' {
  -- if a file path starts with `__`, the `style.path` is ignored
  sound = sound.effect '__core__/sound/gui-click.ogg';

  default = {
    color = colors.default;
    background = image.none; -- no image
  };

  hover = {
    color = colors.hover;
    -- 'buttons.png' is prefixed with `style.path`, because
    -- it doesn't start with `__`, so resulting path is:
    -- '__MyModName__/graphics/buttons.png'
    background = image.monolith 'buttons.png' {
      autoSize = true, pos = 0, size = 3
    };
  };

  clicked = {
    color = colors.clicked;
    background = image.monolith 'buttons.png' {
      autoSize = true, pos = {3,0}, size = 3
    };
  };

  disabled = {
    color = colors.disabled;
    background = image.none;
  };
}
```