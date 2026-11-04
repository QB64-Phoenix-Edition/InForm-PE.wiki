The global variable `__UI_ContextMenuSourceID` holds the ID of the control associated with a ContextMenu control that triggered the event.

This is useful when multiple controls share the same context menu. For example, if you have three picture box controls, each associated with the same context menu, you can use this variable to determine which control was right-clicked.

Example:

```vb
SUB __UI_Click (id AS LONG)
    SELECT CASE id
        Case Form1
        Case PictureBox1
        Case PictureBox2
        Case PictureBox3
        Case MenuItem1
            ' Change the background of the control that triggered the context menu
            Control(__UI_ContextMenuSourceID).BackColor = _RGB(Rnd * 255, Rnd * 255, Rnd * 255)
    END SELECT
END SUB
```
