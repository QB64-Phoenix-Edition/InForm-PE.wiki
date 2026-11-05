The Redraw property triggers a redraw for a specific control when set to True. This is useful when you want to force a single control to redraw without forcing all controls to redraw.

Example:

```vb
Control(myControl).Redraw = True
```

For forcing all controls to redraw, use the global variable [[__UI_ForceRedraw]] instead.
