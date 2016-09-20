> Create a `font` prototype using a concise specification [v0.0.8+](https://github.com/aubergine10/Style/releases/tag/v0.0.8)

## Syntax

```lua
style.font
  '<Name>' {<Settings>}
  '<Name>' {<Settings>} -- chainable!
  ...
```

Where:
* **`<Name>`** (`String`) = Name of font (that will be used in style prototypes)
* **`<Settings>`** = (`Table`) Font properties

### \<Settings>

The `<Settings>` table can contain the following properties:

* **`localeKey`** (`String`) - the locale key that specifies which `.ttf` font file to use (default: the most recently used `localeKey`)
* **`size`** ([`<Number>`](Types#number)) - font size (default: `14`)

## Examples

### New sizes for existing fonts

You can use existing fonts, for example the `default` or `default-bold` fonts that are used for most aspects of the game. This is useful if you just want to add some new sizes:

```lua
style.font -- bigger font sizes:

  'default-24' { size = 24, localeKey = 'default' }
  'default-32' { size = 32 }
  'default-48' { size = 48 }

  'bold-24' { size = 24, localeKey = 'default-bold' }
  'bold-32' { size = 32 }
  'bold-48' { size = 48 }
```

### Adding custom fonts

> Note: This requires Factorio 0.14.3 and above (a [bug was fixed](https://forums.factorio.com/viewtopic.php?t=31916)), so it's a good idea to add a `base >= 0.14.3` dependency to your mods' `info.json` file.

#### Custom font files

If you want to add your own font, you'll first need to include its `.ttf` file in the `/fonts` folder of your mod.

For example: `/fonts/my-cool-font.ttf`

#### Custom font locale keys

Next, you'll need to link to the font from a locale file. This might seem strange, until you realise it allows different font files to be chosen depending on player locale. For example, if a player is Chinese, they don't need a font containing Japanese characters.

Assuming you want the font to be available to all languages for sake of simplicity, create a file `/locale/en/fonts.cfg` and then define the font in that file as follows:

```
[font]
cool-font = __MyMod__/fonts/my-cool-font.ttf
```

This tells the game that a font called 'cool-font' can be found in the file `/fonts/my-cool-font.ttf` within a mod called `MyMod`.

A different font file could be specified in other locales (eg. `/locale/cn/fonts.cfg` for Chinese), but if not the game will default to the font defined in the `en` locale.

#### Custom font prototypes

You just define fonts like the first example, only using the locale key from your `fonts.cfg` file, for example:

```lua
style.font            -- /fonts/my-cool-font.ttf
  'cool-12' { size = 12, localeKey = 'cool-font' }
  'cool-14' { size = 14 }
  'cool-16' { size = 16 }
  'cool-18' { size = 18 }
```

### Using fonts

Most GUI elements have a `font` property, so you can set the font in their style prototype. For example:

```lua
style.label 'cool_label' {
  font = 'cool-14'
}
```

In addition, elements that support fonts can have their font changed at runtime, for example:

```lua
-- start with cool font at size 14
local myLabel = somePlayer.gui.top.add {
  type    = 'label',
  style   = 'cool_label', --> font = 'cool-14'
  caption = 'Hello world!'
}

-- let's set it to size 12:
myLabel.style.font = 'cool-12'
```