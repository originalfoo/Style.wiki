> Retrieve existing raw styles prototypes [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)  
>  
> Note: These are verbose (raw) Factorio-style prototype tables.

## Syntax

When used with no parameters, it returns the container object where all stylesheet prototypes are stored:

```lua
local container = style() --> data.raw['gui-style'].default
```

When called with the name of an existing style sheet, it returns the existing prototype table if found:

```lua
local proto = style 'prototype-name'
-- proto = style prototype table, or nil
```

You can also pass in a 'converter' function as the second parameter to pre-process the prototype before returning it:

```lua
local result = style( 'prototype-name', converter )
-- result = converter(prototype), or nil
```

When passed an _array_ with two values, it will create a new style sheet (but won't allow overwrite of existing style sheets):

```lua
style { 'prototype-name', prototype_table }
-- throws error if 'prototype-name' is already in use
```

## Examples

Basic retrieval of raw prototype:

```lua
local proto = style 'frame-style'
-- proto (table) = the 'frame-style' prototype
```

Changing an existing style (following on from last example):

```lua
-- change default frame title color to red
proto.font_color = color '#f00'

-- alternatively, you could do this:
style( 'frame-style' ).font_color = color '#f00'
```

Remember that the prototypes returned from `style()` are in vanilla Factorio format, not the concise format used to define styles using the [Style API](Style API).

To make a copy of an existing prototype:

```lua
local copy = style( 'frame-style', table.deepcopy )

--[[ Equivalent to:
local copy = table.deepcopy( style 'frame-style' )
--]]

-- change font color of copied prototype
copy.font_color = '#0f0'
```

And we can now create a new style based on the copy:

```lua
style { 'green-title-frame', copy }
-- will throw error if 'green-frame' prototype already exists

-- if you want to allow existing style overwrite, use...
style()['green-title-frame'] = copy
```