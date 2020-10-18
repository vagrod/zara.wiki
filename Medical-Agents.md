Zara knows, what substances are currently in the blood of our player. This information can be accessed via **HealthController.Medicine** property.\
**Medicine** property is a class that contains all the information about the active substances that player consumed or/and injected into his blood. **Medicine.ActiveAgents** property will tell you, what medical agents are currently active.\
Every active medical agent monitor implements **IActiveMedicalAgent** interface and most likely inherits **ActiveMedicalAgent** class. This class is listening to **OnConsumeItem** and **OnApplianceTaken** "events" from **HealthController**, and monitoring, when each particular medical agent activates or deactivates.\
List of **ActiveMedicalAgent**s is initialized in a **ActiveMedicalAgentsMonitorsNode** class. In a constructor it creates all the medical agents monitors. Every **ActiveMedicalAgent** class receives these arguments from a constructor:
- **IGameController** instance
- **MedicalConsumablesGroup** object
- Type of activation curve (**ActiveMedicalAgent.CurveTypes** enum)
- Duration of time, in game minutes, for this agent to stay active

Here is an example of describing the Epinephrine-related medical agent monitor:
``` csharp
new ActiveMedicalAgent(_gc, MedicalConsumablesGroup.EpinephrineGroup, ActiveMedicalAgent.CurveTypes.ActiveImmediately, EpinephrineActiveTime)
```

**ActiveMedicalAgent** class has **PercentOfActivity** property that is calculated relative to the time player took this substance last time, and the curve type that was set from the class constructor. **PercentOfPresence** property returns a "position" on a time scale of the medical agent, i.e. if agent's active time duration is 60 minutes, and 30 minutes already passed, **PercentOfPresence** will return 50f, but its **PercentOfActivity** can have any value according to the given activation curve type.\
Actually, `PercentOfActivity = activationCurve.Evaluate(PercentOfPresence)`\
For example, every substance from Epinephrine group (mostly known as Adrenaline) will cause dramatic heart rate and blood pressure increase in a very short time (**CurveTypes.ActiveImmediately**), and will last for a game hour (**EpinephrineActiveTime = 60f**).

You can access particular medical agent object by reference
``` csharp
var currentPercent = _gc.Health.Medicine.SedativeAgent.PercentOfActivity;
```
or you can use **ActiveAgents** list to iterate through agents that are currently active:
``` csharp
foreach(var agent in _gc.Health.Medicine.ActiveAgents)
...
```
You can also check cached values to know if particular agent is active in blood:
``` csharp
if (_gc.Health.Medicine.IsAntiVenomActive) {
...
```
You can check if any agents are active with **IsAnyAgentActive** property.

`_gc.Health.Medicine` is used, for example, in **MedicalAgentsSideEffectsController** class to calculate the impact on player's vitals from all the medicine and substances he took.
