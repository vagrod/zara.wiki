### not yet released:
- [WasteItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L281) bug fixed for food items when item count can be set to negative value.
- [TryUse](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L431-L454) bug fixed when after wasting food item inventory weight and availability cache was not refreshed
- [ClothesGroups](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/Descriptions/Clothes/ClothesGroups.cs) can now handle [multiple-persons](https://github.com/vagrod/zara/wiki/.NetCore-Demo-Notes) scenario.

#### List of changed files in comparison to v1.05:
```
Zara/Inventory/InventoryController.cs : WasteItem, TryUseAsFood, RebuildCache methods altered
Zara/Inventory/Descriptions/Clothes/ClothesGroups.cs
Zara/Player/BodyStatusController.cs
Zara/Player/WetnessController.cs 
```

---

### **v1.05** ([current](https://github.com/vagrod/zara/releases/tag/1.05)):
- [New]: [Carrying weight](https://github.com/vagrod/zara/wiki/About-inventory-weight) now affects fatigue and stamina when walking/running or swimming
- [New]: Wind speed affects [drying rate](https://github.com/vagrod/zara/wiki/What-Is-Wetness-Level-and-How-Is-It-Calculated) as well
- [Bugfix, Behavior change] Inventory [TryUse](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L431-L454) method will correctly deal with passing fresh food item when there are no actual fresh pieces left. It will switch to spoiled automatically (if any).
- [Bugfix]: [AddItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L716-L742) will recalculate new inventory weight if added item kind does already exist in the inventory.
- [Behavior change]: Inventory [AddItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L716-L742) called with the food item will not automatically add new gathering info entry.

Breaking changes:
- [Drink](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L41) event now has `water` parameter
- [InjectionApplied](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L57) event now has `bodyPart` parameter, `appliance` changed type to `IInventoryItem`
- [Eat](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L42) event added
- [PillTaken](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L43) event added
- [ApplianceTaken](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L44) event added

#### List of changed files in comparison to v1.04:
```
Zara/HealthEngine/HealthController.cs
Zara/Inventory/InventoryController.cs (changes in TryUse, AddItem methods)
Zara/HealthEngine/SideEffects/InventoryHealthEffectsController.cs
Zara/Essentials/StateManaging/Snippets/InventoryHealthEffectsSnippet.cs
Zara/Essentials/StateManaging/Contracts/InventoryHealthEffectsContract.cs
Zara/Player/WetnessController.cs
Zara/Events.cs

Removed unnecessary Serializable attributes here:
Zara/Inventory/InventoryController.cs : Line 12 removed
Zara/Injuries/ActiveInjury.cs : Line 8 removed
Zara/Diseases/ActiveDisease.cs : Line 11 removed
```

---
### **v1.04**:
Breaking changes in comparison to **1.03** and below:
- All Zara events now have an argument "IGameController sender" to distinguish between instances in a [multi-person](https://github.com/vagrod/zara/wiki/.NetCore-Demo-Notes) scenario.
- Enum [BodyParts](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs#L12-L41) moved from ZaraEngine.Injuries namespace to ZaraEngine.Player namespace.