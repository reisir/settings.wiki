# Category properties

> From #@#scripts\generator.ps1

### Type

**Type can only be declared with the category declaration.**

`;@<Type>`

Type controls how the category will be built and how it will appear in the left panel category list. Types include: "Default", "About", "Topic"

If Type is left empty, Settings will assume the category is of the Default type.

#### Default:
* The list item for Default categories is clickable.
* Variables inside Default categories are built.

#### About:
* The list item for About categories is large, bold and clickable.
* Variables inside About categories are built.

About categories are usually used as the first category, with Info variables to provide information about the host skin.

#### Topic:
* The list item for Topic categories is smaller and not clickable.
* Variables inside Default categories are built.

Topic categories are usually used as dividers in the category list. The variables inside are rendered in case you want to use a Topic category as the first category.

### Name

`;;Name=<value>`

Name is the category title both on its page and on the category list.

### Description

`;;Description=<value>`

### Icon

`;;Icon=[\x<hex>]`

Settings uses the Segoe MDL 2 Assets font for category icons. To get the 4-digit <hex> code, refer to [Microsoft's documentation](https://docs.microsoft.com/en-us/windows/uwp/design/style/segoe-ui-symbol-font)


