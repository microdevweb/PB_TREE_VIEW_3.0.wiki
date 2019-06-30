_With this method, you can set a procedure address which will called when then user select this item._

**Remarque**: this callback is only call for this item

`setSelectedCallback(callback)`

For example : 
````
Procedure myProcedure(item.TREE::Item)
  Debug item\getTitle()
EndProcedure

myItem\setSelectedCallback(@myProcedure())

````