# Category properties

```
;;Property=Value
```

# General properties

All [general properties](https://github.com/sceleri/settings/wiki/RainDoc-1.-general-properties) apply.

# Type

**Type can only be declared in the category declaration.**

`;@<Type>`

Type controls how the category will be displayed in the category list. Types include: Default, About, Topic

If Type is left empty, Settings will use Default.

### Default:

The list item for Default categories is clickable.

### About:

The list item for About categories is large, bold and clickable.

About categories are usually used as the first category, with [Info variables](https://github.com/sceleri/settings/wiki/RainDoc-3.-variable-properties#info) to provide information about the host skin.

### Topic:

The list item for Topic categories is smaller and not clickable.

Topic categories are usually used as dividers in the category list. The variables inside are rendered in case you want to use a Topic category as the first category.

# Icon

`;;Icon=[\x<hex>]`

Settings uses the Segoe MDL 2 Assets font for category icons. To get the 4-digit <hex> code, refer to [Microsoft's documentation](https://docs.microsoft.com/en-us/windows/uwp/design/style/segoe-ui-symbol-font)


