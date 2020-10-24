_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about inventory engine [here](https://github.com/vagrod/zara/wiki/Inventory-Controller).

To add a new crafting combination (recipe), go to **InventoryItemsCombinatoryFactory** class, and in its constructor you'll see all the combinations currently created.\
Using simple sfuent syntax, add a new one, like this:
``` csharp
CombinatoryItemBuilder<_type_of_resulted_item_>.Is<_item_one_>().And<_item_two_>()
```
If you want more than two items in a combination do the following:
``` csharp
CombinatoryItemBuilder<_type_of_resulted_item_>.Is<_item_one_>().Plus<_item_two_>().Plus<_item_three_>()/*...Plus<>...Plus<>*/.And<_item_four_>()
```
In any **And** or **Plus** method, you can specify count of items needed:
``` csharp
CombinatoryItemBuilder<_type_of_resulted_item_>.Is<_item_one_>(5).And<_item_two_>(2)
```

Crafting recipe can result not in an item, but in action, like "water + lit torch = turn off the torch". Combinations with special actions are using this syntax:
In any **And** or **Plus** method, you can specify count of items needed:
``` csharp
CombinatoryItemBuilder<_item_type_on_which_the_action_is_executed_>.Is<_item_type_on_which_the_action_is_executed_>().Plus<_item_two_>().WithSpecialAction(_value_from_the_ItemsCombination.SpecialActions_enum_).AvailableWhen(items => _validation_function_that_checks_if_action_can_be_done_and_returns_bool_),
```
Similarly, any combination with special action can contain any number of items involved.\
The action itself should be handled in the **InventorySpecialActionsProcessor** class, where in the **ProcessAction** method you add your logic when **combination.SpecialAction** is equals to one you specified in a combination above.