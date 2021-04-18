Welcome to the Settings wiki!

[Settings](https://github.com/sceleri/settings) is a [Rainmeter](https://rainmeter.net) [skin](https://docs.rainmeter.net/manual-beta/getting-started/) that [generates](https://github.com/khanhas/PowershellRM) [settings](https://github.com/sceleri/settings) [skins](https://docs.rainmeter.net/manual/skins/) for other [Rainmeter](https://rainmeter.net) [skins](https://docs.rainmeter.net/manual-beta/getting-started/#WhatIsASkin).

# Getting started

Settings generates categories and elements for each variable in those categories. 

First, define your about category.

```ini
[Variables]
;@About | Name Example
```

This is the minimum you need for any category.

Then for the first real category and it's variables:

```ini
;@Default | Name Font
;?String | Name Font size
FontSize=18
;?Color | Name Font color 
FontColor=0,0,0
;?Toggle | Name Accurate text
AccurateText=1
```

This will generate a new page called Font and put all of the variables below it on that page. 

Here's the full example.inc file that Settings ships with. You can copy the declarations from it or read the wiki pages for all possible category and variable properties

```ini
[Variables]
;@About | Name Example | Description Example settings skin generated from example.inc
;?Info | Name Settings wiki | Link 1
Link=https://github.com/sceleri/settings/wiki

;@Topic | Name Personalization
;@Default | Name Font | Icon [\xE986]
;?String | Name Font face | Description The font used throughout the skin | DefaultValue Segoe UI
FontFace=Segoe UI
;?Color | Name Font color | DefaultValue 0,0,0 | Description Colour of all text elements
FontColor=43,43,43
;?String | Name Font size | Description The size of all text elements | DefaultValue 18
FontSize=12

;@Topic | Name Skin settings
;@Default | Name Sizing | Icon [\xE740]
;?Integer | Name Height
SkinHeight=300
;?Integer | Name Width
SkinWidth=400
;@Default | Name Miscellanious
;?Toggle | Name Enable automatic sizing | DefaultValue 1
autosize=1
```

