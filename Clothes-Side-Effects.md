There is a place where you can describe how clothes that player is wearing affects his health parameters. It is described in the [ClothesSideEffectsController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/ClothesSideEffectsController.cs).

This controller already has code that will adjust player stamina, run speed, body temperature and heart rate according to the weight of clothes that player has at the moment.\
The [Check](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/ClothesSideEffectsController.cs#L60) method is called every [HealthUpdateInterval](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L22) real seconds to refresh the state.

This controller [listens for OnAdd and OnRemove](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/ClothesSideEffectsController.cs#L56-L57) events of a [Clothes](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs#L100) collection to re-adjust parameters dynamically as player adds or removes clothes.

You can change or add any behavior that will suit your game plan here.