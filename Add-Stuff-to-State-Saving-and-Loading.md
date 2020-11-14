How the state managing engine works, [see here](https://github.com/vagrod/zara/wiki/State-Managing-(Save-and-Load)).

### If you are adding a new inventory item
If you are adding new inventory items and those are descendants of any of existing inventory items base classes without any alterations, then you do not need to do anything extra. They will be saved and loaded automatically correctly.

### If you are adding a new disease
If you are adding a new disease (descendant of [DiseaseDefinitionBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs)), then you need to write code to save and load treatment progress.
1. Override the [IAcceptsStateChange](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Essentials/StateManaging/IAcceptsStateChange.cs)'s [GetState](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Essentials/StateManaging/IAcceptsStateChange.cs#L5) and [RestoreState](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Essentials/StateManaging/IAcceptsStateChange.cs#L7) methods
2. In **GetState** save the treatment nodes to the collections according to their types
3. In **RestoreState** load those settings from those collections and call **RestoreState** method on every treatment object\
See [Flu disease](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Diseases/Descriptions/Flu.cs#L125-L149) as an example.

### If you are adding a new injury
If you are adding a new injury (descendant of [InjuryBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Injuries/InjuryBase.cs)), then you need to write code to save and load treatment progress.
1. Override the [IAcceptsStateChange](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Essentials/StateManaging/IAcceptsStateChange.cs)'s [GetState](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Essentials/StateManaging/IAcceptsStateChange.cs#L5) and [RestoreState](https://github.com/vagrod/zara/blob/bc7127e783df722532c5387d77c2ab9961c0f55e/zara-demo/Assets/Zara/Essentials/StateManaging/IAcceptsStateChange.cs#L7) methods
2. In **GetState** save the treatment nodes to the **ToolsOnlyTreatments** collection
3. In **RestoreState** load those settings from the **ToolsOnlyTreatments** collection and call **RestoreState** method on every treatment object\
See [DeepCut injury](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Injuries/Descriptions/DeepCut.cs#L64-L86) for an example.

For any other object you need to understand how state managing engine works in order to do custom snippets and contracts: [read here](https://github.com/vagrod/zara/wiki/State-Managing-(Save-and-Load))