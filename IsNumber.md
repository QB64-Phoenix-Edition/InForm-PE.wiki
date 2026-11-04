The IsNumber function checks if a string represents a valid number.

Syntax:

```vb
FUNCTION IsNumber%% (n AS STRING)
```

Parameters:
- `n` - The string to check

Returns:
- True (-1) if the string is a valid number
- False (0) if the string is not a valid number

Example:

```vb
IF IsNumber(Text(TextBox1)) THEN
    value# = VAL(Text(TextBox1))
ELSE
    Caption(Label1) = "Please enter a valid number"
END IF
```

This function is useful for validating user input before converting it to a numeric value.
