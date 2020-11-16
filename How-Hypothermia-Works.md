[Hypothermia](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Descriptions/Hypothermia.cs) is a disease that appears when player is beyond some [warmth level](https://github.com/vagrod/zara/wiki/What-Is-Warmth-Level-and-How-Is-It-Calculated).\
Disease itself does not contain any [treatment procedures](https://github.com/vagrod/zara/wiki/Consumables-(pills)-Treatment), and is totally controlled from the [HypothermiaMonitor](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Monitors/HypothermiaMonitor.cs).\
Hypothermia affects player's body temperature, heart rate, blood pressure, fatigue and stamina. Can also result in a food disgust and inability to run

Hypothermia starts when player's warmth level goes below the [HypothermiaWarmthLevelThreshold](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Diseases/Monitors/HypothermiaMonitor.cs#L9).

To start curing hypothermia:
- If initial stage is active -- warmth level must go above `HypothermiaWarmthLevelThreshold + 6f` and stay there until disease is gone.
- If worrying stage is active -- warmth level must go above `HypothermiaWarmthLevelThreshold + 12f` and stay there until disease is gone.
- If critical stage is active -- warmth level must go above `HypothermiaWarmthLevelThreshold + 15f` and stay there until disease is gone.

If during the curing time player's warmth level becomes lower than the according value, disease chain will be inverted back.

For worrying and critical stages there is a chance of death. On a critical stage, chance of death is increased during the [sleep](https://github.com/vagrod/zara/wiki/How-To-Sleep).
