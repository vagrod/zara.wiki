Health side effects from any medical agent are getting activated via **MedicalAgentsSideEffectsController**. It is analyzing what agents are now active in the blood (and how much) and return their delta impact on player's vitals.

Side effects also can watch another player parameters (like fatigue, or whether player is running) and affect any health parameters accordingly (like **FatigueHealthEffectsController**, **RunningHealthEffectsController** or **UnderwaterHealthEffectsController** do).

Every side effects-related classes have **Check** methods that are being called every **HealthController.HealthUpdateInterval** seconds, **OnApplianceTaken** or/and **OnConsumeItem** methods. These classes are being controlled from the **HealthController**.

There is also [ConsumablesSideEffectsController](https://github.com/vagrod/zara/wiki/How-to-add-Health-Side-Effects-for-Consumables) class where you can add side effects for any food that player eats. Write there any logic you want (for example, some kinds of berries can give him insomnia for five hours, or something like that).

If you are adding or altering anything, be sure to [save and load](https://github.com/vagrod/zara/wiki/State-Managing-(Save-and-Load)) all the classes, properties and variables.