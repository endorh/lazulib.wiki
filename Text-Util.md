Lazulib's `TextUtil` class contains a bunch of useful methods to deal with Minecraft's formatted text, that is, `Component` objects.

## Factory methods
- `stc` literal text component (equivalent to `Component.literal`, or `new TextComponent` before 1.19)
- `ttc` translated text component (equivalent to `Component.translatable` or `new TranslatedComponent` before 1.19)
- `optTtc` optional translated text component (empty if the translation is not defined) (useful if you want a diferent placeholder than the translation key)
- `splitStc` split a string into a `MutableComponentList` on line breaks (useful for tooltips)
- `splitTtc` separate a translation text component on each line break (can only be done on the client-side, which knows the actual translations)
- `optSplitTtc` like `splitTtc`, but returns an empty list if the translation key is not defined, instead of a single line with the translation key as a placeholder

## Utility methods
- `subText` extract formatted text from the given positions (like `subString` but for `Component` objects)
- `applyStyle` apply a given style to a specific range of positions within a `Component` (applies the style only to the specified range, preserving any other formatting)

## Link factory methods
- `makeLink` create a link from an URL
- `makeCopyLink` create a link to copy a given text to the clipboard
- `makeFileLink` create a link to open a given file path
- `makeCommandLink` create a link to suggest a given command

## String utility methods
- `addExplicitFormatIndexes` adds explicit indexes to a Java formatting string.
  For example, would translate `"%d %3$d %<d %d"` into `"%1$d %3$d %3$d %2$d"`
