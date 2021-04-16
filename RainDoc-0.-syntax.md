# RainDoc syntax

Syntax used to prepare variable/settings .inc files for generation.

RainDoc syntax includes three special identifiers. A category`;@`, variable`;?` and property`;;` identifier.

RainDoc doesn't prohibit you from using `@`, `?` or `;` in your comments. Just don't start the comment with those characters and you'll be fine :)

### Terms used in the wiki (and syntax cheatsheet)

* Category : RainDoc category `;@`
* Variable : RainDoc variable `;?`
* Property : RainDoc property `;;`
* Value : Uncommented line containing a normal Rainmeter Variable=Value pair
  * `FontColor=0,0,0`

The category indentifier declares a new category and claims every property, variable, variable property and value up to the next category identifier.

The variable indentifier declares a new variable and claims every property and value up to the next value.

If the variable file doesn't contain a category declaration, a placeholder category is created with all of the variables and the file will be treated as completely unformatted.

If a formatted variable file has variables before the first category declaration, those variables are ignored. This could be called a feature.

## Syntax example
```ini
[Variables]
;About category
;@About
;;Name=Example
;;Description=This is an example skin generated from example syntax.

; Categories don't have to contain variables.

; First category
;@Default
;;Name=Colours
;;Description=All the colours used in the example skin.
;Colour palette icon from the Microsoft Segoe MDL2 Assets docs
;https://docs.microsoft.com/en-us/windows/uwp/design/style/segoe-ui-symbol-font
;;Icon=[\xE790]

;?Color
;;Name=Background Color
BG_RGBA=255,255,255,200

;?Color
;;Name=Font Color
;;Description=Color of all text, except links.
FontColor=0,0,0

;?Color
;;Name=Link Color
LinkColor=0,0,200

;lol font is in colors i didn't want to make a category just for it
;?
;;Name=Font
;;Description=Font used in the skin
FontFace=Segoe UI

;Second category

;@
;;Name=Sizes
;;Description=All element sizes

;?Integer
;;Name=Font Size
FontSize=18

;?Integer
;;Name=Skin height
H=300

;?Integer
;;Name=Skin width
W=400
```
