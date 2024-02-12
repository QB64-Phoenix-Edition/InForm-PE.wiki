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

## FUNCTION GetItem

Returns an item's contents.

```vb
DesiredItem$ = GetItem$(ControlID, ItemIndexToRead%)
```
