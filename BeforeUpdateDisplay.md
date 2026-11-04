The BeforeUpdateDisplay event is triggered at approximately 30 frames per second (fps), just before your form is repainted.

You can adjust the refresh rate to a higher number (but not lower than 30) by using the [[SetFrameRate]] method:

```vb
SUB __UI_OnLoad
    SetFrameRate 60
END SUB
```

For most programs, treat `SUB __UI_BeforeUpdateDisplay` as if it was your main program loop.
