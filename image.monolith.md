> A monolith image, commonly used in GUI styles. [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)  
>  
> See [`image.path`](image.path) before using.

## Syntax

```lua
<imageProperty> = image.monolith '<File>' { <Settings> };
```

Where:

* **`<imageProperty>`** (Property) = a property that accepts `type = 'monolith'` image objects
* **`<File>`** (String) = file name, with or without path (see [`image.path`](image.path) for full details)
* **`<Settings>`** (Table) = image settings object

### Settings

The <Settings> table can contain the following properties (all are optional):

* **`autoSize`** ([`<Boolean>`](Types#boolean)) - should the image stretch to element dimensions? (default: `false`)
* **`border`** ([`<Border>`](Types#border)) - image border (default: `nil`)
* **`opacity`** ([`<Number>`](Types#number)) - image opacity (default: `1.0` = fully opaque)
* **`pos`** ([`<Position>`](Types#position)) - the x,y of top-left corner of the image in the file (default: `{0,0}`)
* **`priority`** ([`'<Priority>'`](Types#priority)) - the rendering priority of the image (default: `extra-high-no-scale`) [v0.0.8+](https://github.com/aubergine10/Style/releases/tag/v0.0.8) 
* **`size`** ([`<Size>`](Types#size)) - the width and height of the image (default: remainder of image file)
* **`scale`** ([`<Number>`](Types#number)) - image scaling (default: `1.0` = normal size)
* **`tint`** ([`<Color>`](Types#color)) - apply a color tint to the image (default = `nil`) [v0.0.8+](https://github.com/aubergine10/Style/releases/tag/v0.0.8) 

> Note: The `border`, `opacity`, `scale` and `tint` properties don't appear to have any effect at present.

## Examples

Take a section of `background.png` starting at `x=0, y=3` (`pos`) and with dimensions `w=3, h=3` (`size`) and use it as background for a frame:

```lua
style.frame 'solid-frame' {
  background = image.monolith 'background.png' { pos = {0,3}, size = 3 };
}
```

Use a different image file for the background of each state of a button element, stretching the images to the size of the button:

```lua
style.button 'fancy-button' {
  default = {
    background = image.monolith 'default.png'  { autoSize = true };
  };
  hover = {
    background = image.monolith 'hover.png'    { autoSize = true };
  };
  clicked = {
    background = image.monolith 'clicked.png'  { autoSize = true };
  };
  disabled = {
    background = image.monolith 'disabled.png' { autoSize = true };
  };
}
```