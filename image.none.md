> Used to remove images (rather than specifying a blank image).  
>  
> Note: Only tested on GUI element style prototypes.

## Syntax

```lua
<imageProperty> = image.none;
```

## Examples

Remove the background image from a frame style:

```
style.frame 'no_background' {
  background = image.none;
}
```