This page contains useful tips and tricks for working with InForm-PE.

## Font Files

In the form designer, if you click the label that says **Font:** to the left of the font list, the list will turn into a text field where you can manually enter a font file name.

**Important notes:**

- The font file must be in the same folder as UiEditor.exe (or must be installed on the Windows system), so InForm will find it at edit time.
- The font file must be in the same folder as the .EXE file from your project. If not, the default VGA font will be used instead.

## Saving .frm Only

If you wish to just edit the .frm file without affecting the .bas file, you can go to the Save dialog (File->Save project as) and check "Don't save .bas project (save .frm only)".

If you do that, the .bas file will remain unchanged, but in this case, you should manually add the DIM lines for whatever new controls you may have added.

## Multiple Forms

Multiple forms being controlled by the same application are not possible without some sort of "hack." InForm main editor interface is one program, and the form you edit is another program. Both run simultaneously and exchange data through a local TCP/IP connection to each other.

## Splash Screen

Because QB64 is limited to a single window, the way to implement a splash screen is to have a PictureBox control covering all controls at the start until your load routines are finished. Then you set its .Hidden property to true and carry on.

## Screen Resize

Use the following to resize the screen programmatically:

```vb
Control(__UI_FormID).Width = (whatever width suits you)
Control(__UI_FormID).Height = (whatever height suits you)
```

Alternatively, you can set a form's CanResize property to true so the user can freely resize the form. That will trigger the __UI_FormResized event, from which you can adapt your interface according to the resulting Control(__UI_FormID).Width and Control(__UI_FormID).Height.

## Button Focus

A button that has received focus reacts to a carriage return by executing the code that is placed under that button's __UI_Click. This is normal behavior. You can also activate a focused button with the space bar, as it's standard behavior across Windows versions.

If you create a button with a caption hot-key (by adding an ampersand character before the desired letter), you can also activate it with Alt+Letter at runtime.

Also, set a button as default (by right-clicking it->"Set as default" at design time) and it will also respond to Enter even if the button doesn't have focus (say your user is editing a text field and hits enter).

## Masked Text

If you have `Mask(TextBox1) = "0.0E00"` in your program, InForm will only allow the user to enter numbers in that text field, and they will replace those zeros. The dot and the E will remain in place.

You can see this in action in the editor. As soon as you enter "0.0E00" as a mask to a TextBox control, the Text property will be bound to the new format. It will show "_._E__" providing a feel for how it works.

## Simulating a Click

Simulating a click can be useful during testing of your application. To generate a click programmatically, you can call the __UI_Click sub directly, passing the name (ID) of the control you want to "click."

Example:

```vb
__UI_Click Button1
```
