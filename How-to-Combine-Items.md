_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about crafting and inventory engine [here](https://github.com/vagrod/zara/wiki/Inventory-Controller)

Let's say you have three inventory items --  three instances of [InventoryItemBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/InventoryItemBase.cs) of some sort (selected in your game UI for example), and you want to try craft them.

You need to perform a couple of steps to do that.
1. We need to check if any combinations are registered for these items
``` csharp
var combinatoryResult = ZaraEngine.Inventory.InventoryItemsCombinatoryFactory.Instance.GetMatchedCombinations(item1, item2, item3); // can be any number of items
```
or, if you have an array
``` csharp
var combinatoryResult = ZaraEngine.Inventory.InventoryItemsCombinatoryFactory.Instance.GetMatchedCombinations(items); // can be any number of items
```

`combinatoryResult` is a list of [ItemsCombination](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/Combinatory/InventoryItemsCombinatoryFactory.cs#L94-L117). These are combinations (recipes) that are registered for these three items. Every combination has its Id, and all the code below is using combinations ids instead of [ItemsCombination](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/Combinatory/InventoryItemsCombinatoryFactory.cs#L94-L117) objects.

2. We must check, which combinations our character can in fact craft. You can loop through them and check, which ones are available for crafting right now for example
``` csharp
...
var availabilityResult = _gc.Inventory.CheckCombinationForResourcesAvailability(combinationId);
...
```
The `availabilityResult` (instance of [InventoryCombinatoryResult](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L777-L791)) contains [Result](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L790) property of type [CombinatoryResult enum](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L780-L785) -- that's what we need. We can check it:
``` csharp
if(availabilityResult.Result == InventoryCombinatoryResult.CombinatoryResult.Allowed){
...
```
After that let user select combination that he is allowed to produce.

3. Craft the thing\
With `combinationId` selected by user in hand, we can do actual crafting:
``` csharp
var craftResult = _gc.Inventory.TryCombine(combinationId, checkOnly: false);
```
`craftResult` is also already familiar [InventoryCombinatoryResult](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L777-L791) and contains same [Result](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L790) property -- as we saw in `availabilityResult`.\
Now we can check if crafting was successful:
``` csharp
if(craftResult.Result == InventoryCombinatoryResult.CombinatoryResult.Allowed){
...
```
**Important!** `TryCombine` (if succeed and if `checkOnly` set to **false**) will add resulted item into your inventory automatically. You **do not need** to call [AddItem](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L591-L626).

The resulted item can be accessed via the [ResultedItem](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L788) property. [ResultedItem](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L788) can be null if combination is resulted in a special action and did not produce anything new (more on this [here](https://github.com/vagrod/zara/wiki/How-To-Add-a-New-Crafting-Combination)).\
To check, what resources and how many of them were wasted on this crafting action, you can refer to [ResourcesWasteInfo](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L789) property of the `craftResult`.