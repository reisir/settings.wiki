The base identifiers for categories and variables are `;@` and `;?`, respectively.

Properties are defined with pipe syntax `;?String | Property Value | Property Value `. Property values can contain spaces.

# Category

```;@Type | Property Value | Property Value```

Categories will include all variables until the next category.

[Category types](#category-types) : [Default](#default), [About](#about), [Topic](#topic)

[Category properties](#category-properties) : [Name, Description](#general-properties), [Icon](#icon)

# Variable

```;?Type | Property Value | Property Value```

Variables will use the next uncommented line as their key and value.

[Variable types](#variable-types) : [String](#integer), [Integer](#integer), [Color](#color), [Toggle](#toggle), [Info](#info)

[Variable properties](#variable-properties) :  [Name, Description](#general-properties), [Link](#link)

# Properties

## General properties

### Name

`|Name <value>|`

`Name` is used for titles and the category list.

### Description

`Description` is the subtitle, below the title.

`|Description <value>|`

## Type 

`;@Type` or `;?Type` 

## Category types

### Default

`;@Default`

Default categories are clickable in the category list.

If a category type is not declared, eg. `;@ | Property Value | ... ` Settings will automatically use Default.

### About

`;@About`

The list item for About categories is large, bold and clickable.

About categories are usually used as the first category, with [Info](#info) variables to provide information about the host skin.

### Topic

`;@Topic`

The list item for Topic categories is small and not clickable.

Topic categories are usually used as dividers in the category list.

## Category properties

### Icon

`|Icon [\x<hex>]|`

Settings uses the Segoe MDL 2 Assets font for category icons.

To get the 4-digit <hex> code, refer to [Microsoft's documentation](https://docs.microsoft.com/en-us/windows/uwp/design/style/segoe-ui-symbol-font)

You must include the opening `[\x` and closing `]` as shown in the syntax. If you just put in the 4 digit hex code, Rainmeter will treat it as a string and the Segoe MDL 2 font will not render anything.

## Variable types

### String

`;?String` or `;? `

String variables are displayed using a [String](https://docs.rainmeter.net/manual/meters/string/) meter and controlled with [InputText](https://docs.rainmeter.net/manual/plugins/inputtext/).

If a variable type is not declared, eg. `;? | Property Value | ... ` Settings will automatically use String.

### Integer

`;?Integer`

Integer variables are displayed using a [String](https://docs.rainmeter.net/manual/meters/string/) meter and controlled with [InputText](https://docs.rainmeter.net/manual/plugins/inputtext/).

Ingeger variables have [InputNumber](https://docs.rainmeter.net/manual/plugins/inputtext/#InputNumber) set to `1` which will make the InputText measure only accept numbers. This doesn't stop the user from typing a `-` minus sign nor a `.` decimal point.

### Color

`;?Color`

Color variables are displaying using a [Shape](https://docs.rainmeter.net/manual/meters/shape/#Ellipse) meter and controlled with [RainRGB](https://forum.rainmeter.net/viewtopic.php?t=6215)

### Toggle

`;?Toggle`

Color variables are displaying using a [Shape](https://docs.rainmeter.net/manual/meters/shape) meter and controlled with a [Shape](https://docs.rainmeter.net/manual/meters/shape) meter.

Toggle variables rely on the value being 0 or 1 and Toggle variables will only change the value to 0 or 1.


### Info

`;?Info`

Info variables are special, they do not generate a way to control their value. As such, the key of the variable doesn't matter and can be reused. 

:warning: Be careful not to overwrite any variable you actually use in your skin.

eg. 
```ini
;?Info | Name Settings | Description a settings skin generator
info= 
;?Info | Name GitHub | Link 1
info=https://github.com/sceleri/settings
```

Known problems:
 * Clicking on an Info variable will always `["{Value}"]`, even if `|Link 0|`. 

## Variable properties

### Link

`| Link <0/1>|`

If Link is set to 1, the value of the variable will be underlined when it's hovered over.

Link is 0 by default. 

# Syntax caveats

You can use normal comments (lines that begin with `;`).

Just avoid using `;@` and `;?` in the comment.

You can use both `@` and `?` anywhere:

* Comments
   * `;idk why but if this variable isn't set the skin breaks???`
* RainDoc properties
   * `;@ | Name Miscellaneous | Description These are maybe useful?`
   * `;?Info | Name Email | Description sceleri@zeppe.li`
* Variables
   * `WebParserRegex=(?siU)<Item>(.*)</Item>.*<Item>(.*)</Item>`

Just don't use `;@` or `;?` in the comment, property or value.

If a variable file has variables before the first category declaration, those variables are ignored. This could be called a feature.

If the variable file doesn't contain a category declaration, Settings will log a very rude error.

