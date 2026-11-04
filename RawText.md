The RawText function returns the user input values from a Textbox control with a mask, excluding the mask literals.

When a Textbox has a mask applied (e.g., "000-0000"), the Text array returns the formatted output with mask characters. RawText returns only the actual user input.

Syntax:

```vb
FUNCTION RawText$ (id AS LONG)
```

Parameters:
- `id` - The control ID of the Textbox

Returns:
- The raw user input without mask characters

Example:

```vb
Mask(TextBox1) = "000-0000"
Text(TextBox1) = "555-7038"  ' formatted with mask
raw$ = RawText$(TextBox1)   ' returns "5557038"
```

This is useful when you need to process or store the actual user input without the formatting characters.
