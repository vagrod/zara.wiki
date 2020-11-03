_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

Warmth level describes, how warm our character feels. This score depends on:
- Air Temperature
- Wind Speed
- Player's Wetness Level
- Cold Resistance of character [clothes](https://github.com/vagrod/zara/wiki/Clothes)

This score for the most cosy warm feel is ranged between -5 and +5.\
Higher means warmer\hotter, lower means colder.

Here is a chart that shows how wind coldness score delta is calculated (wind speed (Y axis) vs air temperature (deg C, X axis)):
![Warmth Chart](http://imw.su/WarmthChart_Wind.png)

This chart shows how clothes cold protection affects warmth score (cold protection on X, air temperature on Y). The green zone is this -5..+5 sweetspot:
![Warmth Chart](http://imw.su/WarmthChart_Protection.png)

All these parameters are calculated and combined to give the final warmth score.\
This score is used, for example, in [disease monitors](https://github.com/vagrod/zara/wiki/Disease-Monitors) to decide whether is player cold enough to get flu. Some monitors (like [hypothermia](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Monitors/HypothermiaMonitor.cs) and [hyperthermia](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Monitors/HyperthermiaMonitor.cs) monitors) are heavily relying on this parameter.

If you want to access warmth score frequently, it is recommended to use the cached value: [_gc.Body.WarmthLevelCached](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Player/BodyStatusController.cs#L70) instead of calling [_gc.Body.GetWarmthLevel()](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Player/BodyStatusController.cs#L150) method.