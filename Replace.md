The Replace function performs string replacement in a given text.

Syntax:

```vb
FUNCTION Replace$ (sourceText AS STRING, target AS STRING, replacement AS STRING, caseSensitive AS _BYTE, totalReplacements AS LONG)
```

Parameters:
- `sourceText` - The original text to search in
- `target` - The text to search for
- `replacement` - The text to replace with
- `caseSensitive` - Set to True for case-sensitive search, False for case-insensitive
- `totalReplacements` - Output parameter that returns the number of replacements made

Returns:
- The modified string with replacements applied

Example:

```vb
text$ = "Hello World"
newText$ = Replace(text$, "World", "InForm", False, count%)
' newText$ = "Hello InForm"
' count% = 1
```
