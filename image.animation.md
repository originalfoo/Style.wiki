> An animation, derived from a series of sprites in an image file, primarily used for entities, vehicles, etc. [v0.0.8+](https://github.com/aubergine10/Style/releases/tag/v0.0.8)  
>  
> See [`image.path`](image.path) before using.

## Syntax

```lua
<imageProperty> = image.animation '<File>' { <Settings> };
```

Where:

* **`<imageProperty>`** (Property) = a prototype property that accepts animated image objects
* **`<File>`** (String) = file name, with or without path (see [`image.path`](image.path) for full details)
* **`<Settings>`** (Table) = image settings object

### Settings

The <Settings> table can contain the following properties (all are optional):

* **`blend`** ([`'<BlendMode>'`](Types#blendmode)) - image blend mode (default: `'normal'`)
* **`columns`** ([`<Number>`](Types#number)) - number of columns in the sprite sheet (default: `nil`)
* **`directions`** ([`<Number>`](Types#number)) - number of directions the  entity can face (default: `1`)
* **`flags`** ([`{<Flags>}`](#flags)) - additional image flags (default: `nil`)
* **`frames`** ([`<Number>`](Types#number)) - number of frames per direction, applies to all directions (default: `nil`)
* **`mirror`** ([`<Boolean>`](Types#boolean)) - is the image axially symmetrical? (default: `false`)
* **`pos`** ([`<Position>`](Types#position)) - the x,y of top-left corner of the image in the file (default: `{0,0}`)
* **`priority`** ([`'<Priority>'`](Types#priority)) - the rendering priority of the image (default: `medium`)
* **`scale`** ([`<Number>`](Types#number)) - image scaling (default: `1.0` = normal size)
* **`shift`** ([`<Size>`](Types#size)) - position offset when rendered (default: `{0,0}`)
* **`size`** ([`<Size>`](Types#size)) - the width and height of the image (default: remainder of image file)
* **`speed`** ([`<Number>`](Types#number)) - how fast the animation runs (default: `1`)
* **`tint`** ([`<Color>`](Types#color)) - apply a color tint to the image (default = `nil`)

## Examples

TO-DO