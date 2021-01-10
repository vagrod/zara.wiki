*All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)*

Every clothes item belongs to player's [inventory](https://github.com/vagrod/zara/wiki/Inventory-Controller).\
Clothes inventory items are derived from the [ClothesItemBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs) and have the following additional properties:
- [ClothesType](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs#L17-L20) -- from [ClothesTypes](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs#L6-L15) enum
- [Order](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs#L22) -- order of an clothes item on a body
- [WaterResistance](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs#L27) -- describes water resistance of this item, in percents
- [ColdResistance](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs#L29) -- describes cold resistance of this item, in percents
- [CanBeTool](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/ClothesItemBase.cs#L31-L34) -- describes whether the item can be also a tool

Clothes item's [Name](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/IInventoryItem.cs#L9) property must exactly match its class name in order for clothes groups to work correctly. Clothes items must also reside in the `ZaraEngine.Inventory` namespace.

How to put clothes on and off see [here](https://github.com/vagrod/zara/wiki/How-To-Dress-and-Undress).

### What are Clothes Groups?
These are sets of particular clothing that is treated as an completed set. For example, if you wear **everything** made from fur, you get the Fur Clothing set -- in other words, Clothes Groups are grouping particular clothes together to give player additional bonuses: additional cold- and water resistance.\
These are described in a [ZaraEngine.Inventory.ClothesGroups](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/Clothes/ClothesGroups.cs) class, like this:
``` csharp
Groups = new List<ClothesGroup>(new[]
{
    new ClothesGroup
    {
        Name = "WaterResistantSuit",
        ColdResistanceBonus = 0,
        WaterResistanceBonus = 25,
        Members =
        {
            InventoryController.CommonClothes.WaterproofJacket,
            InventoryController.CommonClothes.WaterproofPants,
            InventoryController.CommonClothes.RubberBoots,
            InventoryController.CommonClothes.LeafHat
       }
   }, 
});
```
Members of a group are not actual inventory items, but **string**s, their **class names**, like `Scarf`.

### How to use?
To check if player has a complete set of clothes, call
``` csharp 
var clothesGroup = ClothesGroups.Instance.GetCompleteClothesGroup(_gc);
```
Or to get the list of possible clothes groups for the player, call
``` csharp
var groups = ClothesGroups.Instance.GetPossibleClothesGroups(_gc);
```

### How Water and Cold Resistances are being calculated?
These resistances are calculated in a [WetnessController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/WetnessController.cs) and [BodyStatusController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs) as a sum of WaterResistance/ColdResistance of all clothing, plus bonus from the [ZaraEngine.Inventory.ClothesGroups](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/Clothes/ClothesGroups.cs) if any.

### Clothes side effects
You can adjust how clothes player is wearing affects his health parameters (such as stamina, run speed, etc.) More on it [here](https://github.com/vagrod/zara/wiki/Clothes-Side-Effects).