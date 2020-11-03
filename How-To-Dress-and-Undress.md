_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about clothes [here](https://github.com/vagrod/zara/wiki/Clothes)\
More about inventory [here](https://github.com/vagrod/zara/wiki/Inventory-Controller)

All character clothes is located in a [_gc.Body.Clothes](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Player/BodyStatusController.cs#L68) collection.\
Add any descendant of a [ClothesItemBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs) class from your inventory to this collection to wear it.\
Remove item from this collection to put it off.\
**Important! You do not need to remove clothes item that you put, from the inventory!**