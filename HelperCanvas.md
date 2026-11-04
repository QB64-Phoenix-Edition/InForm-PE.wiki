The HelperCanvas property holds a pointer (reference) to an image that can be used with PictureBox, Button, and MenuItem controls as an alternative to the LoadImage method.

While LoadImage requires a file path to an image, HelperCanvas allows you to use an image pointer directly. This is useful when working with embedded images or images loaded into memory.

Example:

```vb
Control(ControlID).HelperCanvas = image_ptr&
```

For an embedded image, you can extract this pointer using `_LOADIMAGE` with the `_EMBEDDED$` function:

```vb
$Embed:'.\iconD.png','mpg1'

DIM pic1 AS LONG
pic1 = _LoadImage(_Embedded$("mpg1"), 32, "memory")
Control(Button1).HelperCanvas = pic1
```

See the tutorial on [Icons and Images](https://raw.githack.com/a740g/InForm-PE/refs/heads/master/docs/tutorial/icons_and_images.html) for more details on embedding and extracting images.
