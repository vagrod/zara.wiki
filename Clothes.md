Every clothes item belongs to player's [inventory](https://github.com/vagrod/zara/wiki/Inventory-Controller).\
Clothes inventory items are derived from the **ClothesItemBase** and have the following additional properties:
- **ClothesType** -- from **ClothesItemBase.ClothesTypes** enum
- **Order** -- order of an clothes item on a body
- **WaterResistance** -- describes water resistance of this item, in percents
- **ColdResistance** -- describes cold resistance of this item, in percents
- **CanBeTool** -- describes whether the item can be also a tool

How to put clothes on and off see [here](https://github.com/vagrod/zara/wiki/How-To-Dress-and-Undress)

### What are Clothes Groups?
These are sets of particular clothing that is treated as an completed set. For example, if you wear **everything** made from fur, you get the Fur Clothing set -- in other words, Clothes Groups are grouping particular clothes together to give player additional bonuses: additional cold- and water resistance.\
These are described in a **ZaraEngine.Inventory.ClothesGroups** class, like this:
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
Members of a group are not actual inventory items, but **string**s, their **Name**s.

### How Water and Cold Resistances are being calculated?
These resistances are calculated in a **WetnessController** and **BodyStatusController** as a sum of WaterResistance/ColdResistance of all clothing, plus bonus from the **ZaraEngine.Inventory.ClothesGroup** if any.