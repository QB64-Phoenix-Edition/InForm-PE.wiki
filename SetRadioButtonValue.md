The SetRadioButtonValue method is used to change the value of a RadioButton control or a MenuItem control with bullet style to True at runtime. This method ensures that other RadioButton controls in the same container are properly set to False first.

This is particularly useful for radio button groups and menu items with the BulletStyle set to Bullet.

Syntax:

```vb
SetRadioButtonValue ControlID
```

## Example

```vb
' Change the selected radio button in a group
SetRadioButtonValue RadioButton2
```

## Notes

- For radio buttons: Automatically deselects other radio buttons in the same container (form or frame)
- For menu items: Works with menu items that have MarkerStyle set to Bullet
- This is the recommended way to programmatically change radio button selection, as it handles the group logic automatically
