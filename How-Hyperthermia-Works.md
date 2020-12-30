[Hyperthermia](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Descriptions/Hyperthermia.cs) is a disease that appears when player is above some [warmth level](https://github.com/vagrod/zara/wiki/What-Is-Warmth-Level-and-How-Is-It-Calculated).\
Disease itself does not contain any [treatment procedures](https://github.com/vagrod/zara/wiki/Consumables-(pills)-Treatment), and is totally controlled from the [HyperthermiaMonitor](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Monitors/HyperthermiaMonitor.cs).\
Hyperthermia affects player's body temperature, heart rate, blood pressure, fatigue and stamina. Can also result in a food disgust and inability to run.

Hyperthermia starts when player's warmth level goes above the [HyperthermiaWarmthLevelThreshold](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Diseases/Monitors/HyperthermiaMonitor.cs#L10).

To start curing hyperthermia:
- If initial stage is active -- warmth level must go below `HyperthermiaWarmthLevelThreshold - 6f` and stay there until disease is gone.
- If worrying stage is active -- warmth level must go below `HyperthermiaWarmthLevelThreshold - 12f` and stay there until disease is gone.
- If critical stage is active -- warmth level must go below `HyperthermiaWarmthLevelThreshold - 15f` and stay there until disease is gone.

If during the curing time player's warmth level becomes higher than the according value, disease chain will be inverted back.

For worrying and critical stages there is a chance of death. On a critical stage, chance of death is increased during the [sleep](https://github.com/vagrod/zara/wiki/How-To-Sleep).
