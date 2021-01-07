To adjust how player reacts to being under water, look at the [UnderwaterHealthEffectsController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/UnderwaterHealthEffectsController.cs) class.\
It checks if under-water state is changed or not, measuring game time that player is under the water, alters player's oxygen level as well as his heart rate and blood pressure. This controller also triggers the Drowning death [event](https://github.com/vagrod/zara/wiki/Handling-Zara-Events).

Of course you can alter this behavior to suit your game needs.