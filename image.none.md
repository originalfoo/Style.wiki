> Used to remove images (rather than specifying a blank image). [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)  
>  
> Note: Only tested on GUI element style prototypes.

## Syntax

```lua
<imageProperty> = image.none;
```

Where:

* **`<imageProperty>`** (Property) = a property that accepts `type = 'none'` image objects

## Examples

Remove the background image from a frame style:

```lua
style.frame 'no_background' {
  background = image.none;
}
```