TextBox controls are used to receive text input from the user.

![textbox](images/textbox.png)

With the [[PasswordField]] property you can hide the text typed by the user using Unicode character ● (UTF-8 e2978f).

With the [[Mask]] array you can define a numeric input mask for the text field.

With the [[Multiline]] property, textboxes can accept multiple lines of text. Enter adds line breaks, and the textbox supports scrolling, cursor navigation, and text selection across lines.

To read back what was typed, use the [[Text]] array:

```vb
Var$ = Text(ControlID)
```

The Caption property can be used to display a caption inside the textbox. The caption is hidden as soon as the user starts typing.

### [[Events]]

* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]
* [[TextChanged]]

### [[Methods]]

* [[RawText]]

### [[Properties]] editable at runtime

* [[Align]]
* [[VAlign|Align]]
* [[HasBorder]]
* [[Caption]]
* [[Top/Left/Width/Height|Position and size]]
* [[Font]]
* [[PasswordField]]
* [[Multiline]] - Enable multiline text input with scrolling
* [[Tool tip]]
* [[Color properties]]
* [[Disabled]]
* [[BackStyle]]
* [[Hidden]]
* [[Min and Max]]
