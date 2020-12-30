_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about clothes [here](https://github.com/vagrod/zara/wiki/Clothes)\
More about inventory [here](https://github.com/vagrod/zara/wiki/Inventory-Controller)

All character clothes is located in a [_gc.Body.Clothes](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs#L100) collection.\
Add any descendant of a [ClothesItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs) class from your inventory to this collection to wear it.\
Remove item from this collection to put it off.\
**Important! You do not need to remove clothes item that you put, from the inventory!**