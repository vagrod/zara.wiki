## InventoryController
[InventoryController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs) describes all interaction with player's inventory. 

It contains the following public properties:
- [Items](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L140) (list of all player inventory items)
- [CurrentWeight](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L16-L64) (current calculated inventory weight. Calculated on every Get)
  - For every food item we count weight as **[good food weight] + [spoiled food weight]**
  - For every water vessel item we count weight as **[water inside vessel weight] + [vessel weight itself]**
  - For everything else we count weight as **[weight per unit] * [units count]**
- [RoughWeight](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L14) (cached [CurrentWeight](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L16-L64). It is updated only on every inventory change and is not as precise as [CurrentWeight](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L16-L64). Use this instead of [CurrentWeight](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L16-L64) if you need to access weight frequently and do not need gram-to-gram precision)

**IMPORTANT!** If you are altering [Items](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L140) collection (adding or removing items) on your own without the methods below, be sure to `rebuild availability cache and refresh inventory weight` by calling `RebuildCache` and `RefreshRoughWeight` respectively.

This class has public methods:
- [AddItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L716-L742)
- [GetByName](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L368-L396)
- [GetByType](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L362-L366)
- [RemoveItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L748-L777)
- [HasItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L794-L814)
- [CountOf](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L781-L792)
- [TryCombine](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L228-L274)
- [TryUse](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L431-L454)
- [GetItemCompleteName](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L218-L226)
- [RebuildCache](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L816-L821)
- [RefreshRoughWeight](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L823-L826)

**AddItem** adds a given item to inventory and rebuilds cache.

**GetByName** returns inventory item by its name if exists.

**GetByType** returns inventory item by its type if exists.

**RemoveItem** removes a given item from the inventory and rebuilds cache.

**CountOf** returns count of a given item kind or 0.

**HasItem** checks if player has given inventory item (using cache).

**RebuildCache** rebuilds availability cache for `HasItem` method.

**RefreshRoughWeight** forces to recalculate cached inventory weight.

**TryCombine** executes given items combination, adds resulted item to inventory using **AddItem** method, and returns [InventoryCombinatoryResult](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L899-L913). Method can be called in **checkOnly** mode which will not affect inventory in any way, but will return [InventoryCombinatoryResult](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L899-L913) anyway. Items that implement [IInventoryInfiniteItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/IInventoryInfiniteItem.cs) interface will not be affected.

**TryUse** method returns [ItemUseResult](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L915-L929). It uses given inventory item. Method can be called in **checkOnly** mode which will not affect inventory in any way, but will return [ItemUseResult](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L915-L929) anyway. This method will handle water vessels correctly and will notify [Health Engine](https://github.com/vagrod/zara/wiki/Health-Controller) about item consumption if item is a consumable (which will notify [ConsumablesSideEffectsController](https://github.com/vagrod/zara/wiki/How-to-add-Health-Side-Effects-for-Consumables), every [disease monitor](https://github.com/vagrod/zara/tree/master/zara-demo-unity/Assets/Zara/Diseases/Monitors), every active disease and injury stage, and every active [ConsumableTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatment.cs) node as a result). Item that implements [IInventoryInfiniteItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/IInventoryInfiniteItem.cs) interface will not be affected. 
See **Using Food Items** section below to read about special cases for [FoodItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs).

**GetItemCompleteName** will return full name of an item including all special postfixes (usually, for resources lookup).

This class also contains constants for commonly used item names: [CommonTools](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L92-L105) and [MedicalItems](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L107-L133).

## Inventory Items
Every inventory item is based on [IInventoryItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/IInventoryItem.cs) interface (normally, [InventoryItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/InventoryItemBase.cs) class or its descender).\
Members of [IInventoryItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/IInventoryItem.cs):
- **Name** -- name of the item. This name can be used to get item image and localized name string.
- **Count** of the items of this kind in the inventory
- [Type](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L66-L73) of an item. It can be **Organic**, **Tool**, **Handheld**, **Clothes** and/or **Medical**. This property may tell you, in which section in UI this item you should display, and how this item should be treated by the [health engine](https://github.com/vagrod/zara/wiki/Health-Controller) and inventory engine. Item can belong to multiple groups at a same time. **Tool** items can be displayed for examle in *Tools* UI section and thus will be available for combining.
- **WeightGrammsPerUnit** -- self-explanatory. Describes weight of a single unit of an item.

There are several base classes that fill **Type** property for you. Here is hierarchy of base classes:
```
IInventoryItem
       |
       |____ InventoryItemBase
                     |____ InventoryConsumableItemBase
                     |             |____ FoodItemBase
                     |             |____ InventoryConsumableToolItemBase
                     |             |                |____ InventoryInfiniteConsumableToolItemBase
                     |             |                |____ WaterVesselItemBase
                     |             |____ InventoryMedicalItemBase
                     |                              |____ InventoryInfiniteMedicalItemBase
                     |                              |____ InventoryMedicalToolItemBase
                     |                                           |____ InventoryInfiniteMedicalToolItemBase
                     |____ InventoryToolItemBase
                     |             |____ InventoryInfiniteToolItemBase
                     |____ InventoryHandheldItemBase
                                   |____ InventoryHandheldToolItemBase
                                                    |____ InventoryInfiniteHandheldToolItemBase
```
All "infinite" items implement [IInventoryInfiniteItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/IInventoryInfiniteItem.cs) interface and will not be wasted by [InventoryController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L66). Every particular inventory item is descendant of one of these base classes.\
Some classes treated in a special manner and have additional properties:
- [FoodItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs) -- tells that the item is a food. This will trigger spoil mechanism and you, for example, can separate it in two in your UI -- "good" and "spoiled" -- groups. See section **Using Food Items** below.
- [WaterVesselItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs) -- tells that the item is a water vessel, like flask. This item has doses of water inside, and will trigger *"safe-unsafe"* mechanics, for example, when user collects raw water in a flask that has disinfected water in it. This item is infinite, but can be empty "inside".
- [InventoryMedicalItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/InventoryMedicalItemBase.cs) -- describes medical item in general. Every medical item [can be](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/InventoryMedicalItemBase.cs#L6-L12) **Consumable** (like pills), **Appliance** (like bandage) or **Combinatory** (like bottle of epinephrine or empty syringe), in which case it can't be used directly. 

## Using Food Items
[FoodItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs) class has two methods that tell, how much of item's count is spoiled and how much is fresh: [GetCountSpoiled](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L37-L40) and [GetCountNormal](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L42-L45) accordingly. As *"fresh-spoiled"* logic fully depends on time, these methods have a **DateTime** parameter. You can ask food item, how much of it will spoil at any time point you want.
Every food item has internal [FoodItemsGatheringInfo](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L31) collection. This collection is storing all the information about how much of this food was added and at what time. This collection can be controlled from outside with [AddGatheringInfo](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L47-L50), [TakeOneFromSpoiledGroup](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L56-L71) and [TakeOneFromNormalGroup](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L73-L88) methods (as [InventoryController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs) does). 
Any food item has [MinutesUntilSpoiled](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L54) property that describes, how fast this food will spoil.
If you want to get any food item from inventory controller using [GetByName](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L368-L396) method, you should keep in mind:
- **GetByName will never return instance of a food item from Items collection**. New object will always be returned for any [FoodItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L54).
- If you call [GetByName](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L368-L396) with its [OriginalName](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/FoodItemBase.cs#L29) (like "Meat" for example), you will get a new instance of "Meat" that will have a **Count = fresh "Meat" portions count only** and **IsSpoiled = false**. I.e. you will always get only "fresh" "Meat" count.
- If you want to get spoiled food item, you must call [GetByName](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L368-L396) with **OriginalName + FoodItemBase.SpoiledPostfix** (like **"Meat$Spoiled"**). In that case you will get a new instance of "Meat" which **Count = spoiled portion only** and **IsSpoiled = true**.
- If you pass not-spoiled food item to the [TryUse](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L431-L454) method, and this item has no not-spoiled pieces inside, `TryUse` will automatically use one piece from the spoiled group.
- If you pass spoiled food item to the [TryUse](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L431-L454) method, and this item has no spoiled pieces inside, `InsufficientResources` will be returned.

More on this [here](https://github.com/vagrod/zara/wiki/How-to-Use-Items).

## Using Water Items
Every water vessel item must inherit [WaterVesselItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs) base class. Every water vessel has capacity (how much water -- "doses" -- it can contain), current water level (how many water doses left), and [IsSafe](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L15) flag that tells you, whether this water is drinkable or not (was it disinfected or boiled, or not). Additionally, every water vessel has vessel weight itself, water "dose" weight, date-dime of last fill-in, date-time of last disinfection (or boiling), [IsFull](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L17) flag, and three methods:\
[FillUp](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L46-L53) method makes this vessel full of unsafe water, sets last fill time, and nulls last disinfection time.\
[Disinfect](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L63-L67) method makes water drinkable (safe) and sets last disinfection time.\
Every water vessel has its **Name** and [NamePostfix](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L33-L44). Name will be used to identify item in the inventory, as usual, and [NamePostfix](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/WaterVesselItemBase.cs#L33-L44) can be used to get water-vessel-state-related images and localization strings (**[Item name + $ + Safe/Unsafe + Current doses left]**: like **"Flask$Unsafe3"**).

More on this [here](https://github.com/vagrod/zara/wiki/How-to-Use-Items).

## Medical Consumables Groups
By design, many medical pills can be replaced with some food items (plants or something else). For this purpose [MedicalConsumablesGroup](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/MedicalConsumablesGroup.cs) class exist. It describes list of consumable items that are treated identically by [ConsumableTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatment.cs) (for healing a disease) and other nodes.\
List of such groups are described in [MedicalConsumablesGroup](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/MedicalConsumablesGroup.cs) class (for example, [AntibioticGroup](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/MedicalConsumablesGroup.cs#L14)).

More on this [here](https://github.com/vagrod/zara/wiki/Consumables-Groups).

## Describing Combinations for Crafting
All game's items combinations are described in [InventoryItemsCombinatoryFactory](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Combinatory/InventoryItemsCombinatoryFactory.cs) class and are instances of [ItemsCombination](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Combinatory/InventoryItemsCombinatoryFactory.cs#L94-L117). In [InventoryItemsCombinatoryFactory](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Combinatory/InventoryItemsCombinatoryFactory.cs) class constructor **_variants** variable is initialized using fluent language with the help of [CombinatoryItemBuilder](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Combinatory/Fluent/CombinatoryItemBuilder.cs) class. [See here](https://github.com/vagrod/zara/wiki/How-To-Add-a-New-Crafting-Combination) for more info.

Every combination has [Id](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Combinatory/InventoryItemsCombinatoryFactory.cs#L109) property (**Guid**) which can be used to make a reference to a particular combination in code. Ids are being generated on every game start, so they cannot be used between game sessions.