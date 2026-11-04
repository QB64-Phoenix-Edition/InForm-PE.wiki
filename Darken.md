The Darken function reduces the brightness of a color by a specified percentage.

Syntax:

```vb
FUNCTION Darken~& (WhichColor AS _UNSIGNED LONG, ByHowMuch AS SINGLE)
```

Parameters:
- `WhichColor` - The color to darken (as an _RGB32 value)
- `ByHowMuch` - The percentage to darken (e.g., 90 for 90% of original brightness)

Returns:
- The darkened color as an _RGB32 value

Example:

```vb
originalColor& = _RGB32(255, 255, 255) ' white
darkenedColor& = Darken(originalColor&, 90) ' 90% brightness
```

This function is commonly used to create variations of colors for UI elements like status bars or backgrounds.
