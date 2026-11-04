[[List]] and [[Dropdown list|List]] controls' items are stored in the control's Text property, but they must be manipulated by using the following methods, because they also update important internal variables used to display the control:

## SUB AddItem

Adds a new item to the end of the list.

```vb
AddItem ControlID, "Item"
```

## SUB RemoveItem

Removes the item specified.

```vb
RemoveItem ControlID, ItemIndexToRemove%
```

## SUB ResetList

Erases all list items.

```vb
ResetList ControlID
```

## SUB ReplaceItem

Replaces the text of the specified item with the new one provided.

```vb
ReplaceItem ControlID, ItemIndexToReplace%, "New item"
```

## SUB MoveItem

Moves an item to a new position in the list. The items in between shift over. The selected item stays selected.

```vb
MoveItem ControlID, ItemToMove%, NewPosition%
```

## FUNCTION GetItem

Returns an item's contents.

```vb
DesiredItem$ = GetItem$(ControlID, ItemIndexToRead%)
```

## FUNCTION SelectItem

Locates the first item in the list that matches the given text, sets the .Value property to select it, and returns True if found.

```vb
found%% = SelectItem%%(ControlID, "Item text")
```
