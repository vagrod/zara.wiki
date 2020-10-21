Health side effects from any consumable or appliance are getting activated via **MedicalAgentsSideEffectsController** and **ApplianceSideEffectsController** respectively. They are analyzing what player just consumed, and what appliances he took (like injection of atropine), and return their delta impact on player's vitals.

Side effects also can watch another player parameters (like fatigue, or whether player is running) and affect any health parameters accordingly (like **FatigueHealthEffectsController**, **RunningHealthEffectsController** or **UnderwaterHealthEffectsController** do).

Every side effects-related classes have **Check** methods that are being called every **HealthController.HealthUpdateInterval** seconds, **OnApplianceTaken** or/and **OnConsumeItem** methods. These classes are being controlled from the **HealthController**.
There are also side effects for fatigue, running, inventory overload and underwater swimming that are working the same way.