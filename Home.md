# Welcome to **InForm-PE**'s wiki

![Application-icon-128](images/Application-icon-128.png)

**InForm-PE**'s main goal is to generate event-driven [**QB64-PE**](https://github.com/QB64-Phoenix-Edition/QB64pe) applications. This means that you design a graphical user interface with interactive controls and then write the code to respond to such controls once they are manipulated.

This wiki is a work in progress.

## Interface

InForm Designer's interface consists of a toolbox with all the controls you can add to your form, list properties that are dynamically updated according to the currently selected control and a color mixer, which you use to send color data to the preview. The preview is loaded side-by-side with the editor and allows you to see in real-time how your form is going to look when compiled.

![inform_designer](images/inform_designer.png)

## Tutorial

MPGCAN created a tutorial for InForm that is now hosted on GitHub. You can access it at the following link:

[InForm Tutorial by MPGCAN](https://raw.githack.com/a740g/InForm-PE/refs/heads/master/docs/tutorial/index.html)

## Controls

The following controls are available. Click their names below to read more about each one:

![inform_controls](images/inform_controls.png)

* [[Button]]
* [[Label]]
* [[Textbox]]
* [[NumericTextbox]]
* [[Checkbox]]
* [[Radio button]]
* [[List]]
* [[Dropdown list|List]]
* [[Track bar]]
* [[Progress bar]]
* [[Picture box]]
* [[Frame]]
* [[Toggle switch]]
* [[Menus]]
* [[ContextMenu]]
* [[TabControl]]
* [[DataGrid]]

## Advanced Features

InForm-PE includes several advanced features for building sophisticated applications:

* [[Themes]] - Built-in and custom themes for styling your application (xp, light, dark, and custom themes)
* [[Anchors]] - Controls that automatically move and stretch when forms are resized
* [[PropertyGrid]] - Turn frames into editable property lists with automatic layout and scrolling
* [[TabControl]] - Multi-page forms with tabbed interfaces

## Properties

Controls are manipulated with properties. Key property documentation:

* [[Properties]] - Overview of all available properties
* [[Position and size]] - Top, Left, Width, Height
* [[Font]] - Font management and SetFont method
* [[Color properties]] - BackColor, ForeColor, BorderColor, etc.
* [[Caption]] - Control captions and labels
* [[Text]] - Text content for various controls
* [[Value]] - Control values (for lists, checkboxes, track bars, etc.)
* [[Min and Max]] - Minimum and maximum values
* [[Mask]] - Input masks for text boxes
* [[Disabled]] - Disabling controls
* [[Hidden]] - Hiding controls
* [[Align]] - Text alignment options
* [[VAlign]] - Vertical alignment options
* [[BackStyle]] - Opaque vs transparent backgrounds
* [[HasBorder]] - Border visibility
* [[BorderSize]] - Border thickness (1-10 pixels)
* [[Padding]] - Internal spacing around content
* [[Stretch]] - Image stretching behavior
* [[Tool tip]] - Tooltip text
* [[PasswordField]] - Password masking for text boxes
* [[Word Wrap]] - Text wrapping for labels
* [[Show Percentage]] - Percentage display for progress bars
* [[HelperCanvas]] - Image pointer for controls (alternative to LoadImage)
* [[Redraw]] - Force specific control to redraw
* [[AutoSize]] - Auto-resize labels to fit text
* [[Multiline]] - Enable multiline text input
* [[Searchable]] - Enable search in dropdown lists
* [[Fuzzy]] - Enable fuzzy matching in searchable dropdowns

## Events

Events are SUBs triggered when controls are manipulated:

* [[Events]] - Overview of all available events
* [[Mouse events]] - Click, MouseDown/Up, MouseEnter/Leave
* [[Focus events]] - FocusIn/FocusOut
* [[KeyPress]] - Keyboard input events
* [[Keyboard modifiers]] - Ctrl, Shift, Alt key states
* [[TextChanged]] - Text content changes
* [[ValueChanged]] - Value changes (lists, checkboxes, track bars)
* [[BeforeInit]] - Before form initialization
* [[OnLoad]] - After form is first shown
* [[BeforeUpdateDisplay]] - Before form repaint
* [[BeforeUnload]] - Before program closes

## Methods

Methods are SUBs or FUNCTIONs that change control behavior:

* [[Methods]] - Overview of all available methods
* [[LoadImage]] - Load images into controls
* [[SetCaption]] - Change control captions with hot-key support
* [[SetFocus]] - Set keyboard focus to a control
* [[SetRadioButtonValue]] - Handle radio button groups
* [[List methods]] - AddItem, RemoveItem, ResetList, ReplaceItem, GetItem, MoveItem, SelectItem
* [[MessageBox Function]] - Display message boxes
* [[PictureBox Drawing]] - Drawing on PictureBox controls
* [[SetFrameRate]] - Adjust BeforeUpdateDisplay refresh rate
* [[__UI_DoEvents]] - Keep form responsive during long operations
* [[__UI_Delay]] - Delay while keeping form redrawn

### Helper Functions

* [[Replace]] - String replacement with case sensitivity option
* [[Darken]] - Reduce color brightness by percentage
* [[IsNumber]] - Validate if a string is a valid number
* [[RawText]] - Get raw user input from masked textboxes

## Global Variables and Constants

* [[Global Variables]] - Global variables affecting drawing and input
* [[Constants]] - Boolean constants, alignment constants, message box constants
* [[__UI_ForceRedraw]] - Force immediate redraw
* [[__UI_KeyHit]] - Keyboard input handling
* [[__UI_UnloadSignal]] - Program close signal
* [[__UI_KeepScreenHidden]] - Keep screen hidden
* [[__UI_ContextMenuSourceID]] - ID of control that triggered a context menu

## Tips and Tricks

* [[Tips and Tricks]] - Useful tips for working with InForm-PE (fonts, splash screens, screen resize, button focus, masked text, simulating clicks)

## Extension Libraries

InForm-PE includes a collection of extension libraries for additional functionality. These are documented in the main repository's [docs/](https://github.com/QB64-Phoenix-Edition/InForm-PE/tree/master/docs) directory:

* Data structures (Array, HMap, HSet, LList, Queue, Stack)
* String utilities (String, StringFile)
* File formats (INI manager, GIFPlay for animated GIFs)
* System utilities (Memory, Pathname, Resource, Time, Timer)
* And more

See the [InForm-PE repository](https://github.com/QB64-Phoenix-Edition/InForm-PE) for complete documentation on all extension libraries.
