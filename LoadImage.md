The LoadImage method is used to load a valid image file into a control's helper canvas. It is used to assign icons to [[buttons|Button]] or [[menu items|Menus]] as well as to assign an image file to a [[Picture box]] control.

Usage:

```vb
LoadImage Control(ControlID), ImageFile$
```

If the ImageFile$ specified cannot be found or isn't a valid image, one of the following will happen:

* For [[Button]] and [[Menu item|Menus]] controls, the method ignores the failed load attempt.
* For [[Picture box]] controls, an "image not found" or "invalid image file" warning is shown in the control's canvas.

To reset a control's canvas, pass an empty ImageFile$ to the LoadImage method:

```vb
LoadImage Control(ControlID), ""
```

## Alternative: HelperCanvas Property

The LoadImage method requires a file path to an image. However, if you have a pointer (reference) to an image, you can use the [[HelperCanvas]] property instead. This is useful when working with embedded images or images loaded into memory.

Example:

```vb
Control(ControlID).HelperCanvas = image_ptr&
```

For an embedded image, you can extract this pointer using `_LOADIMAGE` with the `_EMBEDDED$` function. See the tutorial on [Icons and Images](https://raw.githack.com/a740g/InForm-PE/refs/heads/master/docs/tutorial/icons_and_images.html) for more details.
