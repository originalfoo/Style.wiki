> A composite image comprised of four corners and a scaled "+" shape interior, commonly used in GUI styles.  
> 
> ![Corner image](http://i.imgur.com/exO35eR.png)  
> See [this forum topic](https://forums.factorio.com/viewtopic.php?p=151025#p151025) for explanation.  
>  
> Note: The corner size causes extra padding (of the same size) to be added to the `LuaGuiElement` that uses the style. So if you have a button with `padding = 1`, and use a composite image with `corner = 3`, the button gets an equivalent of `padding = 4`.  
>  
> See [`image.path`](image.path) before using.

## Syntax

```lua
<imageProperty> = image.composite '<File>' { <Settings> };
```

Where:

* `<imageProperty>` (Property) = a property that accepts `type = 'composition'` image objects
* `<File>` (String) = file name, with or without path (see [`image.path`](image.path) for full details)
* `<Settings>` (Table) = image settings object

### Settings

The <Settings> table can contain the following properties (all are optional):

* `pos` ([`<Position>`](Types#position)) - the x,y of top-left corner of the image in the file (default: `{0,0}`)
* `corner` ([`<Size>`](Types#size)) - the width and height of the [corner sections](https://forums.factorio.com/viewtopic.php?p=151025#p151025) (default: `{1,1}`)
* `scale` ([`<Number>`](Types#number)) - image scaling (default: `1.0` = normal size)
* `opacity` ([`<Number>`](Types#number)) - image opacity (default: `1.0` = fully opaque)

> Note: The `scale` and `opacity` properties don't appear to have any effect.

## Examples

Add a composite image to frame background:

```lua
style.frame 'bordered-frame' {
  background = image.composite 'toolbar.png' { corner = 3 };
  -- equivalent to: corner = {3,3}
}
```