InForm runs a main loop that processes input and redraws the form. While one of your events is running, that loop is waiting for it to return, so the form isn't updated. Most events return quickly and you don't need to do anything. For events that take longer, call `__UI_DoEvents` inside your loop to keep the form responsive.

Syntax:

```vb
SUB __UI_DoEvents
```

Example:

```vb
'Inside a long loop, keep the form responsive (other events can fire meanwhile):
DO
    '...one step of your work...
    __UI_DoEvents
LOOP UNTIL done
```

For speed-critical calculations, simply don't call it: the form stays as it is until your event returns.
