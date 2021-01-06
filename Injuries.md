Current player injuries are available via [Status.ActiveInjuries](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthState.cs#L45) property of [HealthController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthController.cs#L353).
To check if injury is active right now, call
```csharp
Status.HasActive<T>
i.e.
Status.HasActive<Fracture>
```

To check if injury is active or will be activated later, call

```csharp
Status.HasActiveOrScheduled<T>
i.e.
Status.HasActiveOrScheduled<Fracture>
```
To get active injury (will return [ActiveInjury](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/ActiveInjury.cs) instance), call [GetActive](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthState.cs#L168-L182); or to get injury that is active now or will be activated later, call [GetActiveOfScheduled](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/HealthEngine/HealthState.cs#L184-L198) method.

All injuries are descendants from [InjuryBase](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/InjuryBase.cs) abstract class anddeclared in **ZaraEngine.Injuries** namespace.\
Injuries are very similar to diseases. They also can contain up to 4 stages, they also have fluent language through [InjuryStageBuilder](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/Stages/Fluent/InjuryStageBuilder.cs) class and have chain inversion logic. But they do not have monitors and invert-back abilities.

## Describing Injury Treatment (appliances)
Injuries are very simple. They are treated by appliances (bandages, sponges, splints, etc.), and injury treatment can be described via [ToolsOnlyInjuryTreatment](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/Treatment/ToolsOnlyInjuryTreatment.cs) class. 
This class accepts an array of **tools names** or combinations of tools names and [MedicalAppliancesGroup](https://github.com/vagrod/zara/wiki/Consumables-Groups) instances, **in order** they should be applied.\
Like [MedicalConsumablesGroup](https://github.com/vagrod/zara/wiki/Consumables-Groups), [MedicalAppliancesGroup](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/MedicalAppliancesGroup.cs) describes items that can be treated as same appliance (like AntisepticSponge and Ash in [AntisepticGroup](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Inventory/MedicalAppliancesGroup.cs#L9)).\
After that, its [OnApplianceTaken](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/Treatment/ToolsOnlyInjuryTreatment.cs#L82) method should be passed to [WithTreatmentAction](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/Stages/Fluent/InjuryStageBuilder.cs#L177-L182) method of injury stage **Treatment** fluent node:
``` csharp
_initialStageTreatment = new ToolsOnlyInjuryTreatment(MedicalAppliancesGroup.AntisepticGroup, InventoryController.MedicalItems.Bandage);
...
.Treatment
    .WithTreatmentAction(initialStageTreatment.OnApplianceTaken)
```
This code means that this injury stage should be treated by applying **AntisepticSponge**, and then, in a margin of 10 game minutes, **Bandage** should be applied. After that injury will be declared healed.

Every injury applies to a specific body part ([ZaraEngine.Player.BodyParts](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/BodyStatusController.cs#L12-L41) enum) and have ability to trigger any disease on any stage with some probability (for example [DeepCut](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/Descriptions/DeepCut.cs) injury [can trigger](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/Descriptions/DeepCut.cs#L53) [BloodPoisoning](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Diseases/Descriptions/BloodPoisoning.cs) disease on **Worrying** stage with 35% chance).\
If triggering disease requires body part, body part for disease will be passed from "parent" injury.

If needed tool applied to a body part that is different from the one that was described in [ActiveInjury](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/ActiveInjury.cs), [ToolsOnlyInjuryTreatment](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/Treatment/ToolsOnlyInjuryTreatment.cs) will not "count" this tool as a treatment action for this injury.

Injury can be very light and can heal itself in a given time. Like a [LightCut](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Injuries/Descriptions/LightCut.cs) injury that consists only of one stage that will be healed without user interaction, in one hour:
``` csharp
InjuryStageBuilder.NewStage().WithLevelOfSeriousness(DiseaseLevels.InitialStage)
    .NoDescription()
    .Cut()
    .WillLastForHours(1)
    .WillSelfHealInHours(1)
    .Drains
        .BloodPerSecond(0.001f)
    .WillNotAffectControls()
    .NoTreatment()
    .Build()
};
```
Injury by itself can affect only player's Blood Level. If bandage is applied to a particular body part, health engine will not count blood loss caused by injuries "under the bandage".

Player can have more than one injury. In this case, injury effects are being combined.