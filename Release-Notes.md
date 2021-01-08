### not released yet:
- [Carrying weight](https://github.com/vagrod/zara/wiki/About-inventory-weight) now affects fatigue and stamina when walking/running or swimming
- Wind speed affects [drying rate](https://github.com/vagrod/zara/wiki/What-Is-Wetness-Level-and-How-Is-It-Calculated) as well

#### List of changed files in comparison to v1.04:
```
Zara/HealthEngine/HealthController.cs
Zara/HealthEngine/SideEffects/InventoryHealthEffectsController.cs
Zara/Essentials/StateManaging/Snippets/InventoryHealthEffectsSnippet.cs
Zara/Essentials/StateManaging/Contracts/InventoryHealthEffectsContract.cs
Zara/Player/WetnessController.cs
```

---
### **v1.04** ([current](https://github.com/vagrod/zara/releases/tag/1.04)):
Breaking changes in comparison to **1.03** and below:
- All Zara events now have an argument "IGameController sender" to distinguish between instances in a [multi-person](https://github.com/vagrod/zara/wiki/.NetCore-Demo-Notes) scenario.
- Enum [BodyParts](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs#L12-L41) moved from ZaraEngine.Injuries namespace to ZaraEngine.Player namespace.