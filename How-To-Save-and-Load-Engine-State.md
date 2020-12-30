_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about state management [here](https://github.com/vagrod/zara/wiki/State-Managing-(Save-and-Load))

To save engine state (including the entire inventory [[more on this](https://github.com/vagrod/zara/wiki/Add-Stuff-to-State-Saving-and-Loading)]) and get the state contract object, call this method:
``` csharp
_savedState = ZaraEngine.EngineState.GetState(_gc);
```
This object is ready to be serialized. If you are using serialization that require special attributes to be applied (like XML serialization), change contract objects to your liking in this folder: **[/Zara/Essentials/StateManaging/Contracts](https://github.com/vagrod/zara/tree/master/zara-demo-unity/Assets/Zara/Essentials/StateManaging/Contracts)**\
As long as you do not remove or rename any of the existing fields, nothing will break. All contract data is presented by fields, but you can change them to properties for example if you need so, and add some attributes to them.

To load (restore) engine state, call
``` csharp
ZaraEngine.EngineState.RestoreState(_gc, _savedState, MethodToRestoreWorldTime);
...
private void MethodToRestoreWorldTime(DateTime savedWorldTime){
    _gc.SetWorldTime(savedWorldTime);
}
```
[RestoreState](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Essentials/StateManaging/EngineState.cs#L20-L31) method requires you to restore the world time in order to work correctly. The world time that [RestoreState](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Essentials/StateManaging/EngineState.cs#L20-L31) gives you must be passed to the [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller) object to update the [WorldTime](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/IGameController.cs#L8) property.

***
**Important**: if you are restoring Zara state asyncronously, be sure **not** to call `.Check()` methods on `_gc.Health` and `_gc.Body` during the [RestoreState](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Essentials/StateManaging/EngineState.cs#L20-L31) method execution.\
It is **not recommended** to save or load during the [sleep](https://github.com/vagrod/zara/wiki/How-To-Sleep).
***