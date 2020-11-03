_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about crafting and inventory engine [here](https://github.com/vagrod/zara/wiki/Inventory-Controller)

Bandages, splints and all other similar stuff is a part of **Appliances**. **Appliance** can be a syringe with something for example, but here we're talking about appliances that you can wear. Most of the times we're talking medical stuff.

Let's take the bandage example. In this example `bandage` is a descendant of [InventoryMedicalToolItemBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Inventory/Descriptions/InventoryMedicalToolItemBase.cs) taken from the inventory.\
To put a bandage onto your character, you need to decide where to put it. For this you have the [BodyParts](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Injuries/ActiveInjury.cs#L11-L40) enum.
1. You need to use the item correctly
``` csharp
var usageResult = _gc.Inventory.TryUse(bandage, checkOnly: false);
var bodyPart = BodyParts.LeftBrush;
```
2. You need to check if everything is OK and notify the health engine that appliance is taken
``` csharp
var isUsed = usageResult.Result == ZaraEngine.Inventory.ItemUseResult.UsageResult.UsedAll || usageResult.Result == ZaraEngine.Inventory.ItemUseResult.UsageResult.UsedSingle;

if (isUsed)
{
    _gc.Health.OnApplianceTaken(bandage, bodyPart);
}
...
```
Done. You can access all active appliances with [_gc.Body.Appliances](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Player/BodyStatusController.cs#L66) collection.\
To remove appliance, simply remove the item from the [_gc.Body.Appliances](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Player/BodyStatusController.cs#L66) collection.

If appliance was an injection ([InventoryMedicalItemBase.MedicineKind](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/Descriptions/InventoryMedicalItemBase.cs#L14-L16) = [Appliance](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Inventory/Descriptions/InventoryMedicalItemBase.cs#L10)), then nothing will appear in [_gc.Body.Appliances](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Player/BodyStatusController.cs#L66), but [medical agents](https://github.com/vagrod/zara/wiki/Medical-Agents) will be affected.