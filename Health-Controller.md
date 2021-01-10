[HealthController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs) class is responsible for controlling all player's health parameters, such as:
- Food Level
- Water Level
- Stamina
- Top Blood Pressure
- Bottom Blood Pressure
- Heart Rate
- Body Temperature
- Fatigue Level
- Movement speed and movement ability

The main code of this class is being called once per [HealthUpdateInterval](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L22) constant real seconds (currently, once per second) and modifies player parameters according to environment, player condition (running, walking, sleeping, etc.), current side effects, player's current diseases and injuries.\
All player parameters are linked to the game time, so we can easily fast-forward time in game, and all parameters will be calculated correctly. This is crucial for sleep and blackouts -- where time is being fast-forwarded by minutes or hours. \
[HealthController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L22) also ["animates"](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L700-L740) current player parameters, so they are not "staying still" all the time.

Generally speaking, the task of the Health Controller is to [take the "healthy" ("etalon") player state](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L419-L423) every [HealthUpdateInterval](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L22) real seconds, add to it all the [disease](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L506-L560) and [monitors bonuses](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L626-L656), [update all disease and medical monitors](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L435-L436) and [notify](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L611-L615) the world outside about the health events if any.

This class contains the following sub-controllers:
- [UnderwaterEffectsController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/UnderwaterHealthEffectsController.cs)
- [RunningHealthEffectsController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/RunningHealthEffectsController.cs)
- [FatigueHealthEffectsController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/FatigueHealthEffectsController.cs)
- [InventoryHealthEffectsController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/InventoryHealthEffectsController.cs)
- [MedicalAgentsSideEffectsController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/MedicalAgentsSideEffectsController.cs)
- [ActiveMedicalAgentsMonitorsNode](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Monitors/ActiveMedicalAgentsMonitorsNode.cs)

### HealthController triggers the following [game events](https://github.com/vagrod/zara/wiki/Handling-Zara-Events):

**Health-related deaths (from natural causes):**
- Disease death
- Overdose death
- Heart failure death
- Vitals death (low or high blood pressure, low or high body temperature, low or high heart rate)
- Blood level death
- Dehydration death
- Starvation death

**Visual effects (dizziness, blackouts and LSD):**\
Not the actual visual effects but events that you may [listen to](https://github.com/vagrod/zara/wiki/Handling-Zara-Events) to initiate ones.
- Disease dizziness
- Disease blackout
- Fatigue dizziness
- Fatigue blackout
- Blood level dizziness
- Blood level blackout
- Low body temperature dizziness
- Low body temperature blackouts
- LSD effect trigger

**Force sleep**

- Fatigue force-sleep
- Sedative force-sleep

**Other health-related events**

- Sneeze
- Cough
- High pressure
- Intense running

### Other submodules are triggering these game events:

**Other Deaths:**
- [Hypothermia](https://github.com/vagrod/zara/wiki/How-Hypothermia-Works) death
- [Hyperthermia](https://github.com/vagrod/zara/wiki/How-Hyperthermia-Works) death
- Drowning death (when oxygen ends)
- Drowning event (when stamina ends while swimming or underwater)

**Other events:**
- Player freezed by inventory overload

**HealthController** contains the following public properties:
- [Status](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L353) (current core health parameters)
- [IsTired](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L252-L255) 
- [IsExhausted](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L257-L260) 
- [IsExtremelyExhausted](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L262-L265) 
- [IsSleepDisorder](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L217-L228)
- [IsSleepAllowedByMedicine](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L230-L245)
- [IsInventoryOverload](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L267-L270)
- [UnconsciousMode](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L272)
- [Medicine](https://github.com/vagrod/zara/wiki/Medical-Agents)

[UnconsciousMode](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L272) can be set from outside. If `true`, this flag tells [HealthController](github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs) to trigger **Unconscious Mode** behavior (this property is true when player is sleeping for example). In this mode some optional checks are not being made, but health update frequency is increased.

`HealthController` has [OnConsumeItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L1313) method that is called by the [InventoryController's TryUse](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/InventoryController.cs#L431-L454) method if item is a consumable. `HealthController` notifies every active [disease](https://github.com/vagrod/zara/wiki/Diseases), [medical agent](https://github.com/vagrod/zara/wiki/Medical-Agents) and [consumables side effects controller](https://github.com/vagrod/zara/wiki/How-to-add-Health-Side-Effects-for-Consumables) in turn.

Also, when applying bandages, splints, making injections, we need to call [OnApplianceTaken](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L1347) of the `HealthController` to update the [Appliances](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs#L98) collection and notify all active diseases and [injuries](https://github.com/vagrod/zara/wiki/Injuries) for them to correctly perform [treatment](https://github.com/vagrod/zara/wiki/Appliances-(injections)-Treatment). See [here](https://github.com/vagrod/zara/wiki/How-To-Put-Bandages-and-Stuff) to read more.