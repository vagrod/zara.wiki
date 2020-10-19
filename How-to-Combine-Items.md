_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about crafting and inventory engine [here](https://github.com/vagrod/zara/wiki/Inventory-Controller)

Let's say you have three inventory items --  three instances of **InventoryItemBase** of some sort (selected in your game UI for example), and you want to try craft them.

You need to perform a couple of steps to do that.
1. We need to check if any combinations are registered for these items
``` csharp
var combinatoryResult = ZaraEngine.Inventory.InventoryItemsCombinatoryFactory.Instance.GetMatchedCombinations(item1, item2, item3); // can be any number of items
```
or, if you have an array
``` csharp
var combinatoryResult = ZaraEngine.Inventory.InventoryItemsCombinatoryFactory.Instance.GetMatchedCombinations(items); // can be any number of items
```

`combinatoryResult` is a list of `ItemsCombination`. These are combinations (recipes) that are registered for these three items. Every combination has its Id, and all the code below is using combinations ids instead of **ItemsCombination** objects.

2. We must check, which combinations our character can in fact craft. You can loop through them and check, which ones are available for crafting right now for example
``` csharp
...
var availabilityResult = _gc.Inventory.CheckCombinationForResourcesAvailability(combinationId);
...
```
The **Result** property of `availabilityResult` contains what we need: a value from the **InventoryCombinatoryResult.CombinatoryResult** enum. We can check it:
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
`craftResult` contains same **Result** property as we saw in `availabilityResult`.\
Now we can check if crafting was successful:
``` csharp
if(craftResult.Result == InventoryCombinatoryResult.CombinatoryResult.Allowed){
...
```
**Important!** `TryCombine` (if succeed and if `checkOnly` set to **false**) will add resulted item into your inventory automatically. You **do not need** to call **AddItem**.

The resulted item can be accessed via the **ResultedItem** property. **ResultedItem** can be null if combination is resulted in a special action and did not produce anything new (more on this [here](https://github.com/vagrod/zara/wiki/Inventory-Controller#describing-combinations-for-crafting)).\
To check, what resources and how many of them were wasted on this crafting action, you can refer to **ResourcesWasteInfo** property of the `craftResult`.