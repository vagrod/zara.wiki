*All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)*

Warmth level describes, how warm our character feels. This score depends on:
- Air Temperature
- Wind Speed
- Player's Wetness Level
- Cold Resistance of character [clothes](https://github.com/vagrod/zara/wiki/Clothes)

This score for the most cosy warm feel is ranged between -5 and +5.\
Higher means warmer\hotter, lower means colder.

Here is a chart that shows how wind coldness score delta is calculated (wind speed (Y axis) vs air temperature (deg C, X axis)):
![Warmth Chart](https://github.com/user-attachments/assets/e29db024-bbb9-47d7-a7bf-338c8f96a3ac)

This chart shows how clothes cold protection affects warmth score (cold protection on X, air temperature on Y). The green zone is this -5..+5 sweetspot:
![Cold Protection Chart](https://github.com/user-attachments/assets/fcd3e3fe-5889-4c9a-adda-c3bb81e3b2db)

All these parameters are calculated and combined to give the final warmth score.\
This score is used, for example, in [disease monitors](https://github.com/vagrod/zara/wiki/Disease-Monitors) to decide whether is player cold enough to get flu. Some monitors (like [hypothermia](https://github.com/vagrod/zara/wiki/How-Hypothermia-Works) and [hyperthermia](https://github.com/vagrod/zara/wiki/How-Hyperthermia-Works) monitors) are heavily relying on this parameter.

If you want to access warmth score frequently, it is recommended to use the cached value: [_gc.Body.WarmthLevelCached](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs#L100) instead of calling [_gc.Body.GetWarmthLevel()](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs#L177-L203) method.