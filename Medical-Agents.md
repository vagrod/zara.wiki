Zara knows, what substances are currently in the blood of our player. This information can be accessed via [HealthController.Medicine](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L212-L215) property.\
[Medicine](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L212-L215) property returns a class that contains all the information about the active substances that player consumed or/and injected into his blood. [Medicine.ActiveAgents](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Monitors/ActiveMedicalAgentsMonitorsNode.cs#L98-L101) property will tell you, what medical agents are currently active. This value is not cached, so it is not recommended to use every frame. \
Every active medical agent implements [IActiveMedicalAgent](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L190-L201) interface. [ActiveMedicalAgent](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs) is listening to [OnConsumeItem](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L120-L130) and [OnApplianceTaken](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L112-L118) "events" from [HealthController](https://github.com/vagrod/zara/wiki/Health-Controller), and monitoring, when each particular medical agent activates or deactivates.\
List of [ActiveMedicalAgent](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs)s is initialized in the [ActiveMedicalAgentsMonitorsNode](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Monitors/ActiveMedicalAgentsMonitorsNode.cs) class. In a constructor it [creates](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Monitors/ActiveMedicalAgentsMonitorsNode.cs#L107-L118) all the medical agents monitors. Every [ActiveMedicalAgent](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs) class receives these arguments from a constructor:
- [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller) instance
- [MedicalConsumablesGroup](https://github.com/vagrod/zara/wiki/Consumables-Groups) object
- Type of activation curve ([ActiveMedicalAgent.CurveTypes](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L27-L32) enum)
- Duration of time, in game minutes, for this agent to stay active

Here is an example of describing the Epinephrine-related medical agent monitor:
``` csharp
new ActiveMedicalAgent(_gc, MedicalConsumablesGroup.EpinephrineGroup, ActiveMedicalAgent.CurveTypes.ActiveImmediately, EpinephrineActiveTime)
```

[ActiveMedicalAgent](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs) class has [PercentOfActivity](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L67-L73) property that is calculated relative to the time player took this substance last time, and the curve type that was set from the class constructor. [PercentOfPresence](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L75-L97) property returns a "position" on a time scale of the medical agent, i.e. if agent's active time duration is 60 minutes, and 30 minutes already passed, [PercentOfPresence](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L75-L97)  will return 50f, but its [PercentOfActivity](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L67-L73) can have any value according to the given activation curve type.\
Actually, `PercentOfActivity = activationCurve.Evaluate(PercentOfPresence)`\
For example, every substance from Epinephrine group (mostly known as Adrenaline) will cause dramatic heart rate and blood pressure increase in a very short time ([CurveTypes.ActiveImmediately](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/ActiveMedicalAgent.cs#L29)), and will last for a game hour (**EpinephrineActiveTime = 60f**).

You can access particular medical agent object by reference
``` csharp
var currentPercent = _gc.Health.Medicine.SedativeAgent.PercentOfActivity;
```
or you can use [ActiveAgents](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Monitors/ActiveMedicalAgentsMonitorsNode.cs#L98-L101) list to iterate through agents that are currently active:
``` csharp
foreach(var agent in _gc.Health.Medicine.ActiveAgents)
...
```
You can also check cached values to know if particular agent is active in blood:
``` csharp
if (_gc.Health.Medicine.IsAntiVenomActive) {
...
```
You can check if any agents are active with [IsAnyAgentActive](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Monitors/ActiveMedicalAgentsMonitorsNode.cs#L51) property.

[Medicine](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L212-L215) is used, for example, in [MedicalAgentsSideEffectsController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/SideEffects/MedicalAgentsSideEffectsController.cs) class to calculate the impact on player's vitals from all the medicine and substances he took.

When player [consumes something](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L1285), `HealthController` [notifies medical agents monitor](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L1298) that in turn [updates every medical agent](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Monitors/ActiveMedicalAgentsMonitorsNode.cs#L157).