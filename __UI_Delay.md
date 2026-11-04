Use `__UI_Delay` instead of `_DELAY` in event handlers so that changes made before the wait show up on screen.

Syntax:

```vb
SUB __UI_Delay (seconds AS SINGLE)
```

Example:

```vb
Caption(StatusLB) = "Thinking..."
__UI_Delay .5
```

This delay function keeps the form being redrawn while waiting, unlike the standard QB64 `_DELAY` function.
