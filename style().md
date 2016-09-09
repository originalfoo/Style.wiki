> Retrieve stylesheet prototype or the container where they are stored

## Syntax

When use with no parameters, it returns the container object where all stylesheet prototypes are stored:

```lua
local container = style() --> data.raw['gui-style'].default
```

When called with the name of an existing style sheet, it returns it, along with its name:

```lua
local proto, name = style( 'prototype-name' )
-- proto = style prototype or nil
-- name = first param you passed to style()
```

You can also pass in a 'converter' function as the second parameter to pre-process the prototype before returning it:

```lua
local converted, name = style( 'prototype-name', converter )
-- converted = converter(prototype) or nil
-- name = first param you passed to style()
```

When passed an array with two values, it will create a new style sheet:

```lua
style { 'prototype-name', prototype_table )
-- throws error if 'prototype-name' is already in use
```

## Examples

Basic retrieval:

```lua
local proto, name = style( 'frame-style' )

-- proto (table) = the 'frame-style' prototype
-- name (string) = 'frame-style' (exactly what you passed as first param)
```

Changing an existing style:

```lua
-- change default frame title color to red
style( 'frame-style' ).font_color = color '#f00'
```

Remember that the prototypes returned from `style()` are in vanilla Factorio format, not the concise format used to define styles using the [Style API](Style API).

Let's make a copy of an existing prototype:

```lua
local copy = style( 'frame-style', table.deepcopy )

--[[ Equivalent to:
local copy = table.deepcopy( style( 'frame-style' ) )
--]]

-- change font color of copied prototype
copy.font_color = '#0f0'
```

And we can now create a new style based on the copy:

```lua
style { 'green-frame', copy }
-- will throw error if 'green-frame' prototype already exists

-- if you want to overwrite existing sheet, use...
style() ['green-frame'] = copy
```