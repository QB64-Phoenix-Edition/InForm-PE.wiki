**Lists** present the user with selectable items. **Dropdown-lists** do the same but when they don't have focus, they only show the selected item, so that you have to click the down arrow button to see the rest of the list.

![lists](images/lists.png)

You add items using the AddItem method. At design time you do so by changing the List Items property. To add multiple items, separate them using a new line escape sequence `\n`.

At design time, you can set the [[Value]] property to have an item saved preselected.

At runtime, you can read which item is currently selected by reading the [[Value]] property:

```vb
theItem% = Control(ControlID).Value
```

To read the text of the selected item, use the [[GetItem|List methods]] method.

Dropdown lists can be made searchable with the [[Searchable]] property. When enabled, typing in the dropdown filters the list to show matching items. The [[Fuzzy]] property enables fuzzy matching where letters can have other characters in between (e.g., "rs10" finds "Resistor 10k").

### [[Events]]

* [[ValueChanged]]
* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]
* [[KeyPress]]

### [[Methods]]

* [[AddItem|List methods]]
* [[RemoveItem|List methods]]
* [[ResetList|List methods]]
* [[ReplaceItem|List methods]]
* [[MoveItem|List methods]]
* [[GetItem|List methods]]
* [[SelectItem|List methods]]

### [[Properties]] editable at runtime

* [[HasBorder]]
* [[Caption]]
* [[Top/Left/Width/Height|Position and size]]
* [[Font]]
* [[Tool tip]]
* [[Color properties]]
* [[Disabled]]
* [[BackStyle]]
* [[Hidden]]
* [[Value]]
* [[Searchable]] - Enable search/filter in dropdown lists
* [[Fuzzy]] - Enable fuzzy matching in searchable dropdowns
