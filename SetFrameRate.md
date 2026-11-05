The `SetFrameRate` method adjusts the refresh rate of the [[BeforeUpdateDisplay]] event. The default is approximately 30 frames per second (fps). You can set it to a higher number (but not lower than 30).

Syntax:

```vb
SUB SetFrameRate (FPS AS _UNSIGNED INTEGER)
```

Example:

```vb
SUB __UI_OnLoad
    SetFrameRate 60
END SUB
```

For most programs, treat `SUB __UI_BeforeUpdateDisplay` as if it was your main program loop.
