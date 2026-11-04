A PictureBox control can be used to display a static image file on a form. Alternatively, you can use a PictureBox control as a drawing surface.

![picturebox](images/picturebox.png)

A PictureBox control will maintain a loaded image's aspect ratio if resized by the corner handles.

##### Animated GIF support

PictureBox controls can display animated GIF files using the GIFPlay extension library. To use this feature:

1. Include the GIFPlay extension in your `.bas` file before InForm.bi:

```vb
'$INCLUDE:'InForm/extensions/GIFPlay.bi'
'$INCLUDE:'InForm/InForm.bi'
```

1. Load and play the GIF in your code:

```vb
SUB __UI_OnLoad
    IF GIF_LoadFromFile(GIFPictureBox, "animation.gif") THEN
        GIF_Play GIFPictureBox
    END IF
END SUB

SUB __UI_BeforeUpdateDisplay
    IF GIF_IsLoaded(GIFPictureBox) THEN
        GIF_Draw GIFPictureBox
    END IF
END SUB
```

For complete API reference and more details, see the [GIFPlay documentation](https://github.com/QB64-Phoenix-Edition/InForm-PE/blob/master/docs/GIFPlay.md) in the main repository.

##### Using PictureBox as a drawing surface

You can draw directly onto a PictureBox's surface using QB64's drawing commands:

```vb
BeginDraw PictureBox1
    'Drawing code here
EndDraw PictureBox1
```

### [[Events]]

* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]

### [[Methods]]

* [[LoadImage]]
* [[BeginDraw|PictureBox Drawing]]
* [[EndDraw|PictureBox Drawing]]

### [[Properties]] editable at runtime

* [[Top/Left/Width/Height|Position and size]]
* [[Stretch]]
* [[Tool tip]]
* [[Color properties]]
* [[Hidden]]
* [[HelperCanvas]]
