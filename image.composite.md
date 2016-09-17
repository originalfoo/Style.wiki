> A composite image comprised of four corners and a scaled "+" shape interior, commonly used in GUI styles. [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)   
>  
> See [`image.path`](image.path) before using.

## Syntax

```lua
<imageProperty> = image.composite '<File>' { <Settings> };
```

Where:

* **`<imageProperty>`** (Property) = a property that accepts `type = 'composition'` image objects
* **`<File>`** (String) = file name, with or without path (see [`image.path`](image.path) for full details)
* **`<Settings>`** (Table) = image settings object

### Settings

The <Settings> table can contain the following properties (all are optional):

* **`corner`** ([`<Size>`](Types#size)) - the width and height of the [corner sections](https://forums.factorio.com/viewtopic.php?p=151025#p151025) (default: `{1,1}`)
* **`opacity`** ([`<Number>`](Types#number)) - image opacity (default: `1.0` = fully opaque)
* **`pos`** ([`<Position>`](Types#position)) - the x,y of top-left corner of the image in the file (default: `{0,0}`)
* **`priority`** ([`'<Priority>'`](Types#priority)) - the rendering priority of the image (default: `extra-high-no-scale`) [v0.0.8+](https://github.com/aubergine10/Style/releases/tag/v0.0.8) 
* **`scale`** ([`<Number>`](Types#number)) - image scaling (default: `1.0` = normal size)
* **`tint`** ([`<Color>`](Types#color)) - apply a color tint to the image (default = `nil`) [v0.0.8+](https://github.com/aubergine10/Style/releases/tag/v0.0.8) 

> Note: The `opacity`, `scale` and `tint` properties don't appear to have any effect at present.

## Corner setting

The main feature of composite images is that their corners are treated separately to the rest of the image.

The `corner` setting determines the size (width and height) of the top-left corner, all the other corners are the same size. When the GUI element is displayed on screen, the 4 corners are drawn in its corners without any scaling.

![Corner image](http://i.imgur.com/exO35eR.png)  

> Note: The corner size causes extra padding (of the same size) to be added to the `LuaGuiElement` that uses the style. So if you have a button with `padding = 1`, and use a composite image with `corner = 3`, the button gets an equivalent of `padding = 4`. 

The corners are separated by a 1x1 pixel cross that is used to draw the interior of the GUI element. The left portion of the cross is stretched between the top-left and bottom-left corners, the same sort of thing happens with the other bits of the cross. The centre pixel of the cross is then used to fill the entire remaining interior of the GUI element.

See [this forum topic](https://forums.factorio.com/viewtopic.php?p=151025#p151025) for more information.

## Examples

Add a composite image to frame background:

```lua
style.frame 'bordered-frame' {
  background = image.composite 'toolbar.png' { corner = 3 };
  -- equivalent to: corner = {3,3}
}
```