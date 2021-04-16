# RainDoc syntax

Syntax used to prepare variable/settings .inc files for generation.

## Structure

Settings generates the settings skin with two major elements. Categories and variables. The main skin (and the internal settings object used for generation) contains `n` categories and each category can contain `n` variables.

eg. each page in the generated settings skin is it's own category and each item on a page is a variable.

By default Settings will generate the settings skin and load it with the first category selected.

## Category syntax

```
;@<Category Type>
;;<Property>=<Value>
...
;?<Variable Type>
...
;@ | EOF
```

The settings .inc must start a category declaration. Or more accurately, Settings' parsing begins from the first category declaration. So if you have "categoryless" variables before the first category begins, Settings will not detect them.
