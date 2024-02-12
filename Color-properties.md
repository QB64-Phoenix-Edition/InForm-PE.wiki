The color properties hold _UNSIGNED LONG values representing the_RGB32 color that will be used to print a control's [[caption]] or [[text]]. You can also pass color values using hexadecimal values (using the prefix &H) directly.

![mixer](images/mixer.png)

## Foreground and background

```vb
Control(ControlID).ForeColor = _RGB32(Red%, Green%, Blue%)
Control(ControlID).BackColor = _RGB32(Red%, Green%, Blue%)
```

## Selected items

The SelectedForeColor and SelectedBackColor properties refer to selected items in lists and menus.

```vb
Control(ControlID).SelectedForeColor = _RGB32(Red%, Green%, Blue%)
Control(ControlID).SelectedBackColor = _RGB32(Red%, Green%, Blue%)
```

## Border

Some controls can have a border around them, and you change its color using the BorderColor property:

```vb
Control(ControlID).BorderColor = _RGB32(Red%, Green%, Blue%)
```
