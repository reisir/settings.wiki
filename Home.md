[Settings](https://github.com/sceleri/settings) is a [Rainmeter](https://rainmeter.net) [skin](https://docs.rainmeter.net/manual-beta/getting-started/) that [generates](https://github.com/khanhas/PowershellRM) [settings](https://github.com/sceleri/settings) [skins](https://docs.rainmeter.net/manual/skins/) for other [Rainmeter](https://rainmeter.net) [skins](https://docs.rainmeter.net/manual-beta/getting-started/#WhatIsASkin).

# Quick-start guide

First, define your about category under `[Variables]`

```ini
;@About | Name Example
```

This is the minimum you need for an about category.

Then define the first real category and it's variables:

```ini
;@Default | Name Font
;?String | Name Font size
FontSize=18
;?Color | Name Font color 
FontColor=0,0,0
;?Toggle | Name Accurate text
AccurateText=1
```

Settings will generate a page called Font and put all of the variables in that category on that page. All variables declared after `;@Font` belong to that category.

Here's a full example variable file that's also included in Settings. You can copy the declarations from it or read the [syntax](https://github.com/sceleri/settings/wiki/RainDoc-syntax) page for all possible category and variable properties (they're not all used in the example)

```ini
[Variables]
;@About | Name About | Description an example settings skin generated from example.inc
;?Info | Name Settings wiki | Link 1
Link=https://github.com/sceleri/settings/wiki

;@Topic | Name Personalization | Icon [\xE771]
;@Default | Name Font | Icon [\xE986]
;?String | Name Font face | Description The font used throughout the skin
FontFace=Segoe UI
;?Color | Name Font color | Description Colour of all text elements
FontColor=43,43,43
;?String | Name Font size | Description The size of all text elements
FontSize=12

;@Topic | Name Skin settings
;@Default | Name Sizing | Icon [\xE740]
;?Integer | Name Height
SkinHeight=300
;?Integer | Name Width
SkinWidth=400
;@Default | Name Miscellanious
;?Toggle | Name Enable automatic sizing
autosize=1
```

