## InventoryController
**InventoryController** describes all interaction with player's inventory. 

It contains the following public properties:
- **Items** (list of all player inventory items)
- **CurrentWeight** (current calculated inventory weight. Calculated on every Get)
  - For every food item we count weight as **[good food weight] + [spoiled food weight]**
  - For every water vessel item we count weight as **[water inside vessel weight] + [vessel weight itself]**
  - For everything else we count weight as **[weight per unit] * [units count]**
- **RoughWeight** (cached **CurrentWeight**. It is updated only on every inventory change and is not as precise as **CurrentWeight**. Use this instead of **CurrentWeight** if you need to access weight frequently and do not need gram-to-gram precision)

This class has public methods:
- **AddItem**
- **GetByName**
- **RemoveItem**
- **HasItem**
- **CountOf**
- **TryCombine**
- **TryUse**
- **GetItemDescription**
- **GetItemCompleteName**

**AddItem** adds a given item to inventory and rebuilds cache.

**GetByName** returns inventory item by its name if exists.

**RemoveItem** removes a given item from the inventory and rebuilds cache.

**CountOf** returns count of a given item kind or 0.

**HasItem** checks if player has given inventory item (using cache).

**TryCombine** executes given items combination, adds resulted item to inventory using **AddItem** method, and returns **InventoryCombinatoryResult**.  Method can be called in **checkOnly** mode which will not affect inventory in any way, but will return **InventoryCombinatoryResult** anyway. Items that implement **IInventoryInfiniteItem**  interface will not be affected.

**TryUse** method returns **ItemUseResult**. It uses given inventory item. Method can be called in **checkOnly** mode which will not affect inventory in any way, but will return **ItemUseResult** anyway. This method will handle water vessels correctly and will notify [Health Engine](https://github.com/vagrod/zara/wiki/Health-Controller) about item consumption if item is a consumable (which will notify **ConsumablesSideEffectsController**, every disease monitor, every active disease and injury stage, and every active **ConsumableTimedTreatment** node as a result). Item that implements **IInventoryInfiniteItem**  interface will not be affected. 
See **Using Food Items** section below to read about special cases for **FoodItemBase**.

**GetItemDescription** will return user-friendly string describing giving item for use in UI. It will check user settings and will use according metrics system for weight.

**GetItemCompleteName** will return full name of an item including all special postfixes (usually, for resources lookup).

This class also contains constants for commonly used item names: **CommonTools** and **MedicalItems**.

## Inventory Items
Every inventory item is based on **IInventoryItem** interface (normally, **InventoryItemBase** class or its descender).\
Members of **IInventoryItem**:
- **Name** -- name of the item. This name will be used to get item image and localized name string.
- **Count** of the items of this kind in the inventory
- **Type** of an item. It can be **Organic**, **Tool**, **Handheld** and/or **Medical**. This property tells, in which sections in UI this item will be displayed, and how this item will be treated by [health engine](https://github.com/vagrod/zara/wiki/Health-Controller) and inventory engine. Item can belong to multiple groups at a same time. **Tool** items can be displayed for examle in _Tools_ UI section and thus will be available for combining.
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
                     |             |                |____ InventoryInfiniteMedicalItemBase
                     |             |____ InventoryMedicalToolItemBase
                     |                              |____ InventoryInfiniteMedicalToolItemBase
                     |____ InventoryToolItemBase
                     |             |____ InventoryInfiniteToolItemBase
                     |____ InventoryHandheldItemBase
                                   |____ InventoryHandheldToolItemBase
                                                    |____ InventoryInfiniteHandheldToolItemBase
```
All "infinite" items implement **IInventoryInfiniteItem** interface and will not be wasted by **InventoryController**. Every particular inventory item is descendant of one of these base classes.\
Some classes treated in a special manner and have additional properties:
- **FoodItemBase** -- tells that the item is a food. This will trigger spoil mechanism and this item will be separated in UI in two -- "good" and "spoiled" -- groups. See section **Using Food Items** below. Items of this kind are scannable.
- **WaterVesselItemBase** -- tells that the item is a water vessel, like flask. This item has doses of water inside, and will trigger "_safe-unsafe_" mechanics, for example, when user collects raw water in a flask that has disinfected water in it. This item is infinite, but can be empty "inside". Items of this kind are scannable.
- **InventoryMedicalItemBase** -- describes medical item in general. Every medical item can be **Consumable** (like pills), **Appliance** (like bandage) or **Combinatory** (like bottle of epinephrine or empty syringe), in which case it can't be used directly. 

## Using Food Items
**FoodItemBase** class has two methods that tell, how much of item's count is spoiled and how much is fresh: **GetCountSpoiled** and **GetCountNormal** accordingly. As "_fresh-spoiled_" logic fully depends on time, these methods have a **DateTime** parameter. You can ask food item, how much of it will spoil at any time point you want.
Every food item has internal **FoodItemsGatheringInfo** collection. This collection is storing all the information about how much of this food was added and at what time. This collection can be controlled from outside with **AddGatheringInfo**, **TakeOneFromSpoiledGroup** and **TakeOneFromNormalGroup** methods (as **InventoryController** does). 
Any food item has **MinutesUntilSpoiled** property that describes, how fast this food will spoil.
If you want to get any food item from inventory controller using **GetByName** method, you should keep in mind:
- **GetByName will never return instance of a food item from Items collection**. New object will always be returned for any **FoodItemBase**.
- If you call **GetByName** with its **OriginalName** (like "Meat" for example), you will get a new instance of "Meat" that will have a **Count = total "Meat" count minus spoiled portion** and **IsSpoiled = false**. I.e. you will always get only "fresh" "Meat" count.
- If you want to get spoiled food item, you must call **GetByName** with **OriginalName + FoodItemBase.SpoiledPostfix** (like **"Meat$Spoiled"**). In that case you will get a new instance of "Meat" which **Count = spoiled portion only** and **IsSpoiled = true**.
- For "**ExtinguishFire**" key, **GetByName** will return first water vessel which contain at least one dose of water. 

## Using Water Items
Every water vessel item must inherit **WaterVesselItemBase** base class. Every water vessel has capacity (how much water -- "doses" -- it can contain), current water level (how many water doses left), and **IsSafe** flag that tells you, whether this water is drinkable or not (was it disinfected or boiled, or not). Additionally, every water vessel has vessel weight itself, water "dose" weight, date-dime of last fill-in, date-time of last disinfection (or boiling), **IsFull** flag, and three methods:\
**FillUp** method makes this vessel full of unsafe water, sets last fill time, and nulls last disinfection time.\
**DrinkOnce** method decreases water-doses-left count by 1.\
**Disinfect** method makes water drinkable (safe) and sets last disinfection time.\
Every water vessel has its **Name** and **NamePostfix**. Name is used to identify item in the inventory, as usual, and **NamePostfix** is used to get water-vessel-state-related images and localization strings (**[Item name + $ + Safe/Unsafe + Current doses left]**: like **"Flask$Unsafe3"**). To get full item name, use **InventoryController.GetItemCompleteName** method.

## Medical Consumables Groups
By design, many medical pills can be replaces with some food items (plants or something else). For this purpose **MedicalConsumablesGroup** class exist. It describes list of consumable items that are treated identically by **ConsumableTimedTreatment** (for healing a disease) and other nodes.\
List of such groups are described in **MedicalConsumablesGroup** class (for example, **AntibioticGroup**).

## Describing Combinations for Crafting
All game's items combinations are described in **InventoryItemsCombinatoryFactory** class and are instances of **ItemsCombination**. In **InventoryItemsCombinatoryFactory** class constructor _**variants** variable is initialized using fluent language with the help of **CombinatoryItemBuilder** class. Fluent approach lets you easily describe any combination of any items, set resource consumption by each item and describe outcome for this combination. For example, here is a combination description for **FishingRodWithBait**:
``` csharp
CombinatoryItemBuilder<FishingRodWithBait>.Is<AkanaTreeSticks>().Plus<Pin>().Plus<Rope>().And<Worm>()
```

**FishingRodWithBait** item can have for example a mirror combination, using different set of items:
``` csharp
CombinatoryItemBuilder<FishingRodWithBait>.Is<FishingRod>().And<Worm>()
```

You can set items consumption too:
``` csharp
CombinatoryItemBuilder<LeafHat>.Is<NeedleAndThread>().And<AkanaTreeLeaves>(20)
```
This combination says that it requires 20 items of **AkanaTreeLeaves** type and a **NeedleAndThread** item. If items count is not specified, it defaults to 1.

Combination can be described to be handled with a **special action**, like
``` csharp
CombinatoryItemBuilder<Flask>.Is<Flask>().Plus<DisinfectingPellets>().WithSpecialAction(ItemsCombination.SpecialActions.DisinfectWater).AvailableWhen(items => !ItemByType<Flask>(items).IsSafe),
```
Special actions list is described by **ItemsCombination.SpecialActions** enum. Availability function will be called each time user triggers combination in UI, and if false, combination will not be shown (like in this example special action of disinfecting flask of water will be available only if flask contains unsafe water).

The action itself should be handled in **InventorySpecialActionsProcessor** class in **ProcessAction** method, which is called automatically by **InventoryController** when **TryCombine** method is called and special action is assigned to a combination.

Every combination has **Id** property (**Guid**) which can be used to make a reference to a particular combination in code. Ids are being generated on every game start, so they cannot be used between game sessions.