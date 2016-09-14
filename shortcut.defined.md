> Check if a shortcut key sequence is already defined. [v0.0.6+](https://github.com/aubergine10/Style/releases/tag/v0.0.6)  
>  
> Note: This only works in `data.lua`, `data-final-fixes.lua` or any script they require. It won't work in `control.lua`.

## Syntax

```lua
if shortcut.defined '<Keys>' then
  -- do something different
end
```

Where:

* `<Keys>` is a keyboard shortcut, such as `'Alt + P'`

## Notes

It's unlikely that you'll need this method, because the main [`shortcut` API](shortcut API) allows a preference list of keys to be specified when defining shortcuts (and that feature uses `shortcut.defined` internally).