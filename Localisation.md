> How to maketext translatable...

## Locale objects in GUI

Any [LuaGuiElement](http://lua-api.factorio.com/latest/LuaGuiElement.html) that has a `.caption` can be localised if you provide the caption in the correct format.

String literals will be treated as static text:

```lua
somePlayer.gui.top.add {
  caption = 'Static label caption!', -- static text
  style = 'label_style',
  type = 'label'
}
```

To make it localisable, specify a **locale key**, in a table, like so:

```lua
somePlayer.gui.top.add {
  caption = { 'label.my-caption' }, -- locale key: label.my-caption
  style = 'label_style',
  type = 'label'
}
```

## Locale objects in prototypes

You can also use locale objects in prototype definitions, there's two ways to do it:

```lua
{
  type = '<Type>',
  name = '<Name>',
  -- ....
},
```

By default, all prototypes generate two locale keys based on their `<Type>` and `<Name>`:

* `<Type>-name.<Name>` - short name
* `<Type>-description.<Name>` - longer description

For example, if you define an `item` called `test`, it's locale keys will be:

* `item-name.test`
* `item-description.test`

For more advanced use, you can set the `localised_name` property to override the locale key for the name. For example:

```lua
{
  type = '<Type>',
  name = '<Name>',
  localised_name = { 'custom.thing' }, -- custom locale object
  -- ....
},
```

This is extremely useful as you can also include parameters and use nesting ([forum topic](https://forums.factorio.com/viewtopic.php?p=208239#p208239)).

## Locale files

Locale files tell the game what text to show for various locale keys, with each line in the file defining one association:

```
<LocaleKey> = <LocaleString>
```

**Filename and type:** 

Locale files must be named `<Filename>.cfg`, where `<Filename>` can be anything you want. The `.cfg` must be in lowercase, and the file must be UTF-8 without BOM format (Tip: just copy an existing file and edit that).

You can have multiple `.cfg` files per language folder, the game will treat them as one big file. It's beneficial to split different types of thing in to separate locale files, for example `gui.cfg` for GUI elements, `items.cfg` for items, `entities.cfg` for entities, and so on.

**Folder:**

Locale files must be placed in a folder `/locale/<Language>/` within your mod folder, where `<Language>` is a two character [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes#Partial_ISO_639_table) language code.

For example, `en` is the code for English, which is also the default game language.

If the game can't find a particular locale key in the players' chosen language, it will default to using the `en` language for that key.

**Example:**

To translate the `label` GUI element from the earlier example, we'd make a `gui.cfg` file in the `en` (English) locale folder, so `/locale/en/gui.cfg`, which would look something like:

```
label.my-caption = Translated label caption!
```

To translate the `test` item from the earlier example, we'd make an `item.cfg` file in the same folder, so `/locale/en/item.cfg`, which would look something like:

```
item-name.test = Name of test item
item-description.test = Description of \ntest item

custom.test = Custom name for test item
```

You can add line feeds in to descriptions by using `\n` (FYI: this also works in the `description` property of your mods' `info.json`).

## Key groups

Locale keys starting with the same text, followed by a `.` period, can be grouped together under a heading. This makes files easier to read and maintain.

For example, if we had several labels, all starting with `label.`, we could group them under a `[label]` heading like this:

```
[label]
my-caption = Text for label.my-caption
another-caption = Text for label.another-caption
```

Note how we've removed `label.` from the locale keys - the game will automatically add it back in based on the `[label]` heading.

The same applies to prototype locale keys:

```
[item-name]
test = Name of test item

[item-description]
test = Description of test item

[custom]
test = Custom name for test item
```

## Parameters

So far, we've looked at basic text translation. But what happens if you want a changeable nvalue to appear within that text? That's where parameters come in.

For example, let's add the player name and index as parameters to our label caption:

```lua
somePlayer.gui.top.add {
  caption = {
    'label.my-caption', -- the locale key
    somePlayer.name,    -- __1__ = player name
    somePlayer.index    -- __2__ = player index
  },
  style = 'label_style',
  type = 'label'
}
```

Note: Parameters are always typecast to `<String>` type, so the numeric `somePlayer.index` above would be turned in to a string automatically.

We can choose what parameters to show in our locale file. For example, if we just want to show the player name:

```
[label]
my-caption = Player name is __1__.
```

If the player name was `factorian`, the label would show: `Player name is factorian.`

Maybe we want to show the index and name, so we could change that to:

```
[label]
my-caption = Player __2__ is called "__1__".
```

If the `factorian` player has index `3`, the label would show: `Player 3 is called "factorian".`

Note: To mark something as a parameter, you only need to prefix it with `__`, the suffix is optional so long as the following character isn't an identifier character (alphanumeric, `.`, `_` and `-`). The example above would work just as well as:

```
[label]
my-caption = Player __2 is called "__1".
```

Without the quotes, however, it would need to be:

```
[label]
my-caption = Player __2 is called __1__.
```

...because `.` is a valid identifier character.

## Special parameters

There's a few [special parameters](https://forums.factorio.com/viewtopic.php?f=25&t=32775) that you can use in your locale strings:

* **`__CONTROL__<EventName>__`** - the [shortcut keys](shortcut-API) used to trigger an event
  * `__CONTROL__` is shorthand for `control.`
* **`__hold__`** and **`__press__`** - keyboard and mouse interactions
  * ⚠️ _These don't seem to work in mods_
  * Commonly used with `__CONTROL__` for example:
  * `__press __CONTROL__close-gui__`
* **`__ENTITY__<Name>__`** - short name for entity `<name>`, for example: `__ENTITY__iron-ore__`
  * References `entity-name.<Name>`
* **`__ITEM__<name>__`** - short name for item `<name>`, for example: `__ITEM__defender-capsule__`
  * References `item-name.<Name>`

> There doesn't seem to be a reference for technology or fluid names ([forum topic](https://forums.factorio.com/viewtopic.php?f=25&t=32775)).

## Nested locale objects

It's possible to nest locale objects within other locale objects, for example:

```lua
somePlayer.gui.top.add {
  caption = {
    'label.my-caption', -- the locale key
    somePlayer.name,    -- __1__ = player name
    somePlayer.index,   -- __2__ = player index
    {'type.player'}     -- __3__ = type of thing
  },
  style = 'label_style',
  type = 'label'
}
```

And in our locale file:

```
[type]
player = Player

[label]
my-caption = __3__ __2__ is called "__1__".
```

## Concatenate locale strings

This is useful when locale text is already defined elsewhere and you don't want to add new keys to your locale files.

If a locale object has an [empty key](https://forums.factorio.com/viewtopic.php?p=51558#p51558), it's parameters (localised where necessary) will be concatenated, for example: `{'', {'item-name.iron-axe'}, ' test'}`

```lua
somePlayer.gui.top.add {
  caption = {
    '',                     -- empty locale key
    {'item-name.iron-axe'}, -- reference existing locale key
    ' test'                 -- static value to append
  },
  style = 'label_style',
  type = 'label'
}
```

The label will show something like: `Iron axe test`