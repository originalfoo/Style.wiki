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

> It's unlikely that you'll need this method, because the main [`shortcut` API](shortcut API) allows a preference list of keys to be specified when defining shortcuts (and that feature uses `shortcut.defined` internally).

All existing shortcuts are checked whenever the method is called, ensuring that even shortcuts defined without the `shortcut` API will still be detected.

Whenever a new shortcut is detected, regardless of how it is added, it will be [logged](https://github.com/aubergine10/Style/wiki/shortcut%20API#logging) to the game log file. This makes it much easier to locate and identify shortcut conflicts. (Note: Shortcuts hard-coded in the base game are not logged as mods have no access to them).