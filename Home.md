# Welcome to **InForm-PE**'s wiki

![Application-icon-128](images/Application-icon-128.png)

**InForm-PE**'s main goal is to generate event-driven [**QB64-PE**](https://github.com/QB64-Phoenix-Edition/QB64pe) applications. This means that you design a graphical user interface with interactive controls and then write the code to respond to such controls once they are manipulated.

This wiki is a work in progress.

## Interface

InForm Designer's interface consists of a toolbox with all the controls you can add to your form, list properties that are dynamically updated according to the currently selected control and a color mixer, which you use to send color data to the preview. The preview is loaded side-by-side with the editor and allows you to see in real time how your form is going to look after compiled.

![inform_designer](images/inform_designer.png)

## Tutorial

MPGCAN created a tutorial for InForm that is now hosted on GitHub. You can access it at the following link:

[InForm Tutorial by MPGCAN](https://raw.githack.com/a740g/InForm-PE/refs/heads/master/docs/tutorial/index.html)

## Controls

The following controls are available as of Beta 8. Click their names below to read more about each one:

![inform_controls](images/inform_controls.png)

* [[Button]]
* [[Label]]
* [[Textbox]]
* [[NumericTextbox]]
* [[Checkbox]]
* [[Radio button]]
* [[List]]
* [[Dropdown list|List]]
* [[Track bar/Slider|Track Bar]]
* [[Progress bar]]
* [[Picture box]]
* [[Frame]]
* [[Toggle switch]]
* [[Menus]]
* [[ContextMenu]]
* [[TabControl]]

## Advanced Features

InForm-PE includes several advanced features for building sophisticated applications:

* [[Themes]] - Built-in and custom themes for styling your application (xp, light, dark, and custom themes)
* [[Anchors]] - Controls that automatically move and stretch when forms are resized
* [[PropertyGrid]] - Turn frames into editable property lists with automatic layout and scrolling
* [[TabControl]] - Multi-page forms with tabbed interfaces

## Extension Libraries

InForm-PE includes a collection of extension libraries for additional functionality. These are documented in the main repository's [docs/](https://github.com/QB64-Phoenix-Edition/InForm-PE/tree/master/docs) directory:

* Data structures (Array, HMap, HSet, LList, Queue, Stack)
* String utilities (String, StringFile)
* File formats (INI manager, GIFPlay for animated GIFs)
* System utilities (Memory, Pathname, Resource, Time, Timer)
* And more

See the [InForm-PE repository](https://github.com/QB64-Phoenix-Edition/InForm-PE) for complete documentation on all extension libraries.
