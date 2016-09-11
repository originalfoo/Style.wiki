> The global `style` object is used to create and retrieve [`LuaGuiElement`](http://lua-api.factorio.com/latest/LuaGuiElement.html) style prototypes.

## Features

* [`style()`](style\(\)) - interact directly with `data.raw['gui-style'].default`
* [`style.flow`](style.flow) - define flow stylesheet
* [`style.frame`](style.frame) - define frame stylesheet
* [`style.scrollpane`](style.scrollpane) - define scroll pane stylesheet
* [`style.button`](style.button) - define button / sprite-button stylesheet
* [`style.label`](style.label) - define label stylesheet

## Future plans

* `style.textbox`
* `style.grid` - for `table` styles
* `style.checkbox`
* `style.progress` - for `progressbar` styles
* any others?