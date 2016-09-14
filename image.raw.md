> A raw image sprite with no fancy stuff (most commonly used in non-GUI prototypes) [v0.0.3+](https://github.com/aubergine10/Style/releases/tag/v0.0.3)  
>  
> See [`image.path`](image.path) before using.

## Syntax

```lua
<imageProperty> = image.raw '<File>' { <Settings> };
```

Where:

* **`<imageProperty>`** (Property) = a property that accepts `type = 'monolith'` image objects
* **`<File>`** (String) = file name, with or without path (see [`image.path`](image.path) for full details)
* **`<Settings>`** (Table) = image settings object

### Settings

The <Settings> table can contain the following properties (all are optional):

* **`autoSize`** ([`<Boolean>`](Types#boolean)) - should the image stretch to element dimensions? (default: `false`)
* **`pos`** ([`<Position>`](Types#position)) - the x,y of top-left corner of the image in the file (default: `{0,0}`)
* **`size`** ([`<Size>`](Types#size)) - the width and height of the image (default: remainder of image file)
* **`scale`** ([`<Number>`](Types#number)) - image scaling (default: `1.0` = normal size)
* **`opacity`** ([`<Number>`](Types#number)) - image opacity (default: `1.0` = fully opaque)
* **`priority`** ([`'<Priority>'`](Types#priority)) - image priority (default: `'extra-high-no-scale'`)

> Note: The `scale` and `opacity` properties don't appear to have any effect, particularly when used in GUI styles.

## Examples

Extract a section of `sprites.png`, starting at `x=0, y=3` (`pos`), with dimensions `w=3, h=3` (`size`):

```lua
local mySprite = image.raw 'sprites.png' { pos = {0,3}, size = 3 };
```