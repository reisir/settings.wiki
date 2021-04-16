# Variable properties

Variable properties.

```
;;Property=Value
```

# General properties

All [general properties](https://github.com/sceleri/settings/wiki/RainDoc-1.-general-properties) apply.

# Type

**Type can only be declared in the variable declaration.**

`;?<Type>`

Type controls how the Variable's value will be displayed and changed. A Title and a Description meter will always be generated for each Variable.

Types include: `String, Integer, Color, Toggle, Info`

If Type is left empty, Settings will use `String`.

### String

Display:
* [String meter](https://docs.rainmeter.net/manual/meters/string/)

Control:
* [InputText](https://docs.rainmeter.net/manual/plugins/inputtext/) measure

### Integer

Display:
* [String meter](https://docs.rainmeter.net/manual/meters/string/)

Control:
* [InputText measure](https://docs.rainmeter.net/manual/plugins/inputtext/) with [InputNumber=1](https://docs.rainmeter.net/manual/plugins/inputtext/#InputNumber)

### Color

Display:
* Ellipse [shape meter](https://docs.rainmeter.net/manual/meters/shape/#Ellipse) 

Control:
* [RainRGB](https://forum.rainmeter.net/viewtopic.php?t=6215)

Known issues:
* RainRGB doesn't run consistently.

### Toggle

Display: 
* Toggle switch [shape meter](https://docs.rainmeter.net/manual/meters/shape)

Control: 
* Toggle switch [shape meter](https://docs.rainmeter.net/manual/meters/shape)

### Info

Info is a special variable Type, it does not generate a control meter/measure. Info Variables display their value as a hyperlink. 

Info variables are mostly used with [About categories](https://github.com/sceleri/settings/wiki/RainDoc-2.-category-properties#about)

Display:
* [String meter](https://docs.rainmeter.net/manual/meters/string/)

Control: 
* None

# DefaultValue

`;;DefaultValue=<value>`

DefaultValue holds the default value of the variable. After Reset functionality is added to [Settings](https://github.com/sceleri/settings), resetting will set each variable that has a DefaultValue to the specified value.

