_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about crafting and inventory engine [here](https://github.com/vagrod/zara/wiki/Inventory-Controller)

Let's say you have an item ([InventoryItemBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/InventoryItemBase.cs) of some sort) selected in your inventory UI, and user pressed USE.\
You need to call the Inventory Controller:
``` csharp
var usageResult = _gc.Inventory.TryUse(item, checkOnly: false);
```

`usageResult` contains [ItemUseResult](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L793-L807) instance. You can check what happened with this item: [Result](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L805) ([UsageResult enum](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L795-L801)) property.
- If [Result](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L805) is **UsedSingle**, then [Count](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/IInventoryItem.cs#L10) property of the item was decremented. _See how WaterVesselItem and FoodItem are being used_
- If [Result](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L805) is **UsedAll**, then item was removed from the inventory. _See how WaterVesselItem and FoodItem are being used_
- If [Result](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L805) is **InsufficientResources**, then nothing is happened because, for example, water flask is empty.
- If [Result](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L805) is **Unapplicable**, then you are trying to use item that cannot be used itself (for example, an empty syringe)

If **checkOnly** is **true**, then [TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429) will not do anything with items, and will only simulate the usage.

### How items marked with [IInventoryInfiniteItem](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/IInventoryInfiniteItem.cs) are treated
These items (for example, needle and thread) are not affected by [TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429), and always will return [UsedSingle](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L797).

### How WaterVesselItem items are treated
Detailed info see [here](https://github.com/vagrod/zara/wiki/Inventory-Controller).\
To fill your water vessel with water, call
``` csharp
flaskWithWater.FillUp(WorldTime.Value);
```
Every [FillUp](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L46-L53) call causes the whole thing to become not safe ([IsSafe](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L15)=**false**)\
To disinfect the water inside, call [Disinfect](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L63-L67)
``` csharp
flaskWithWater.Disinfect(WorldTime.Value);
```
To boil (which also disinfects) the water inside, call [Boil](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L69-L74)
``` csharp
flaskWithWater.Boil(WorldTime.Value);
```
You can always access last filling up, disinfecting and boiling times with [LastFillTime](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L21), [LastDisinfectTime](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L23) and [LastBoilTime](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L25) properties.\
[TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429) will return [InsufficientResources](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L783) if [DosesLeft](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L9) is `0`.\
When [TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429) returns [UsedSingle](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L797), then [Count](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/IInventoryItem.cs#L10) has not changed, but [DosesLeft](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L9) is now decremented.\
When [TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429) returns [UsedAll](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L798), then [Count](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/IInventoryItem.cs#L10) has not changed, item remains in the inventory, but [DosesLeft](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L9) is now `0`.

### How FoodlItem items are treated
Any item that derives from [FoodItemBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs) is expected to be [Count](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/IInventoryItem.cs#L10) of `1`, because it is a container for the fresh and spoiled pieces.\
To put new fresh piece of food into the item, call
``` csharp
var countOfPieces = 3;

foodItem.AddGatheringInfo(_gc.WorldTime.Value, countOfPieces);
```
This will add `3` pieces to the fresh group.\
To get fresh food item of a particular type from the inventory, call
``` csharp
var freshMeat = _gc.Inventory.GetByName("Meat");
```
... where **meat** is the [Name](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/IInventoryItem.cs#L9) of your food item. You'll get the **new instance** of requested food item with [Count](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/IInventoryItem.cs#L10)=count of fresh pieces.

To get spoiled food item, call
``` csharp
var spoiledMeat = _gc.Inventory.GetByName($"Meat{FoodItemBase.SpoiledPostfix}");
```
You'll get the **new instance** of requested food item with [Count](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/IInventoryItem.cs#L10)=count of spoiled pieces.\
Detailed info see [here](https://github.com/vagrod/zara/wiki/Inventory-Controller).
#### If you [TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429) fresh item
Piece from a fresh group is taken, and fresh group pieces count inside this inventory item decremented.\
For example, if we have [Meat](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/Food/Meat.cs) with 3 fresh pieces and 4 spoiled pieces, we will end up with the [Meat](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/Food/Meat.cs) item with 2 fresh pieces and 4 spoiled.\
If fresh pieces count became `0`, [UsedAll](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L798) will be returned. Otherwise [UsedSingle](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L797) will be returned.\
If fresh pieces count is `0`, then [InsufficientResources](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L799) will be returned, even if this item has something in his spoiled group.

#### If you [TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429) spoiled item
Piece from a spoiled group is taken, and spoiled group pieces count inside this inventory item decremented.\
For example, if we have [Meat](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/Food/Meat.cs) with 3 fresh pieces and 4 spoiled pieces, we will end up with the [Meat](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/Food/Meat.cs) item with 3 fresh pieces and 3 spoiled.\
If spoiled pieces count became `0`, [UsedAll](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L798) will be returned. Otherwise [UsedSingle](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L797) will be returned.\
If spoiled pieces count is `0`, then [InsufficientResources](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L799) will be returned, even if this item has something in his fresh group.

If [TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429) call with [FoodlItemBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs) resulted in both spoiled and fresh groups to become `0`, [TryUse](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L429) will remove this item from the inventory.