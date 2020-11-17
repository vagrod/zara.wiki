_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about inventory engine [here](https://github.com/vagrod/zara/wiki/Inventory-Controller).

To add a new crafting combination (recipe), go to [InventoryItemsCombinatoryFactory](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Combinatory/InventoryItemsCombinatoryFactory.cs) class, and in its constructor you'll see all the combinations currently created.\
Using simple fluent syntax, add a new one, like this:
``` csharp
CombinatoryItemBuilder<_type_of_resulted_item_>.Is<_item_one_>().And<_item_two_>()
```
If you want more than two items in a combination do the following:
``` csharp
CombinatoryItemBuilder<_type_of_resulted_item_>.Is<_item_one_>().Plus<_item_two_>().Plus<_item_three_>()/*...Plus<>...Plus<>*/.And<_item_four_>()
```
In any [And](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/Combinatory/Fluent/CombinatoryItemBuilder.cs#L83-L95), [Is](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/Combinatory/Fluent/CombinatoryItemBuilder.cs#L59-L67) or [Plus](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/Combinatory/Fluent/CombinatoryItemBuilder.cs#L69-L81) method, you can specify count of items needed:
``` csharp
CombinatoryItemBuilder<_type_of_resulted_item_>.Is<_item_one_>(5).And<_item_two_>(2)
```

Crafting recipe can result not in an item, but in action, like "water + lit torch = turn off the torch". Combinations with special actions are using this syntax:
``` csharp
CombinatoryItemBuilder<_item_type_on_which_the_action_is_executed_>.Is<_item_type_on_which_the_action_is_executed_>().Plus<_item_two_>().WithSpecialAction(_value_from_the_ItemsCombination.SpecialActions_enum_).AvailableWhen(items => _validation_function_that_checks_if_action_can_be_done_and_returns_bool_),
```
where `items` is a collection of all player's inventory items. You can use [ItemByType](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Inventory/Combinatory/InventoryItemsCombinatoryFactory.cs#L69-L76) method to quickly get item of a needed type from this collection.\
Similarly, any combination with special action can contain any number of items involved, and you also can specify items count as well.\
The action itself should be handled in the [InventorySpecialActionsProcessor](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/InventorySpecialActionsProcessor.cs) class, where in the [ProcessAction](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/InventorySpecialActionsProcessor.cs#L15) method you add your logic when **combination.SpecialAction** is equals to one you specified in a combination above.