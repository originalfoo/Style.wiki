> Retrieve stylesheet prototype or the container where they are stored

## Syntax

When use with no parameters, it returns the container object where all stylesheet prototypes are stored:

```lua
local container = style() --> data.raw['gui-style'].default
```

When called with the name of an existing style sheet, it returns it, along with its name:

```lua
local prototype, name = style( 'prototype-name' ) --> table containing prototype
```

If the specified prototype doesn't exist, `nil` is returned as first value.

## Example

Basic retrieval:

```lua
local proto, name = style('frame-style')

-- proto will be a table containing the 'frame-style' prototype
-- name will be the string prototype name you specified, 'frame-style'
```

Changing an existing style:

```lua
-- change default frame title color to red
style('frame-style').font_color = color '#f00'
```

Remember that the prototypes returned from `style()` are in vanilla Factorio format, not the concise format used to define styles using the [Style API](Style API).