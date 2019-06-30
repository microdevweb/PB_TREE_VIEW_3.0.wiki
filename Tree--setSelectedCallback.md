_For use this method, you must create a procedure like this._

```
Procedure myProcedure(item.TREE::Item)
    ; my code
 EndProcedure
```

_call the method with the address of your procedure like this_

`setSelectedCallback(@myProcedure())`

_After you enjoy of all methods of Item class when the user selected a item (the item must be selectable)_