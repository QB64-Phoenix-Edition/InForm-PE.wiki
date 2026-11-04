# ContextMenu

A **ContextMenu** is a popup menu that appears when you right-click on a control. It contains MenuItem controls and provides quick access to common actions for that control.

## Creating a ContextMenu

To add a context menu to your form:

1. Go to **Insert > Context Menu** or right-click your form and choose "Add context menu control"
2. Add MenuItem controls to the context menu by going to **Insert > Menu Item**
3. Attach the context menu to a control by setting the control's **ContextMenuID** property to the context menu's ID

## How it works

- ContextMenu controls are not visible on the form by default
- They appear when you right-click on a control that has the ContextMenuID property set
- MenuItems inside the context menu work the same as regular menu items
- You can add hot-key shortcuts, icons, separators, and check marks just like regular menus
- The context menu can be shared among multiple controls

## Example

```vb
SUB __UI_LoadForm
    ' Attach context menu to a PictureBox control
    Control(PictureBox1).ContextMenuID = __UI_GetID("ContextMenu1")
END SUB

SUB __UI_Click (id AS LONG)
    SELECT CASE id
        CASE ContextMenu1Copy
            ' Handle copy action
            CopyImage
    END SELECT
END SUB
```

## Properties

### ContextMenu-specific properties

- **ContextMenuID** (on other controls): The ID of the context menu to attach to this control

### Shared with MenuBar/MenuItem

- [[Caption]]
- [[Align]]
- [[Tool tip]]
- [[Disabled]]
- [[Hidden]]

## Techniques

- Add hot-key shortcuts using the [[SetCaption]] method by adding an ampersand before the desired letter ("&Copy", "C&ut")
- Add a separator by finishing the item before the desired separator position with a hyphen ("Save &as...-")
- Menu items can have an icon (must be a regular image, not an .ico file). Use the [[LoadImage]] method or set the "Image file" property in the editor.
- Menu items can be checked by setting the Value property to True
- Menu items can be grouped with bullets (like RadioButton controls). Set the MarkerStyle to Bullet and set the value to true
- Use the **SetRadioButtonValue** method to change the value of a bullet-style menu item at runtime

## Events

ContextMenu controls and their MenuItems fire the same events as regular menus:

- [[Click|Mouse events#click]] - Fired when a menu item is clicked

## See also

- [[Menus]] - For general menu documentation
- [[SetCaption]] - For adding hot-key shortcuts
- [[LoadImage]] - For adding icons to menu items
