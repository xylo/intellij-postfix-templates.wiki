This template file provides templates for
* [kantan.xpath](https://github.com/nrinaudo/kantan.xpath) library and
* [kantan.regex](https://github.com/nrinaudo/kantan.regex) library.

String templates:
* `.xp` - expands to xpath expression `xp"$expr$"` and adds some kantan imports to your imports list
* `.rx` - expands to regular expression `rx"$expr$"` and adds some kantan imports to your imports list
* `.evalRegex` - expands to `$expr$.evalRegex(rx"$END$")` and adds some kantan imports to your imports list
