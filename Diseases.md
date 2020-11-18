Current player diseases are available via [Status.ActiveDiseases](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/HealthEngine/HealthState.cs#L43) property of [HealthController](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/HealthEngine/HealthController.cs#L353).
To check if disease is active right now, call
```csharp
Status.HasActive<T>
i.e.
Status.HasActive<Flu>
```

To check if disease is active or will be activated later, call

```csharp
Status.HasActiveOrScheduled<T>
i.e.
Status.HasActiveOrScheduled<Flu>
```
To get active disease (will return [ActiveDisease](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/ActiveDisease.cs) instance if found), call [GetActive](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/HealthEngine/HealthState.cs#L168-L182) or to get disease that is active now or will be activated later, call [GetActiveOrScheduled](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/HealthEngine/HealthState.cs#L184-L198) method.

All diseases are descendants from [DiseaseDefinitionBase](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs) abstract class. All diseases are declared in **ZaraEngine.Diseases** namespace.

Every disease can contain up to 4 disease stages. Each stage is described by [DiseaseStage](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Stages/DiseaseStage.cs) class. [StageBuilder](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Stages/Fluent/StageBuilder.cs) class can be used to describe each disease stage in an easy way by using fluent syntax.\
Every disease stage describes its healing procedures via [Treatment](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/Fluent/IStageTreatmentNode.cs#L6) fluent node and according [Actions](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/Fluent/StageBuilder.cs#L371-L376). Treatment can be described with consumables (such as pills or any food), or with appliance (such as injections or suction pump).

To read general info about how disease treatment works, see [here](https://github.com/vagrod/zara/wiki/How-disease-treatment-works).

Every disease has the following virtual methods:
- [Check](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L30-L33) (is being called every [HealthUpdateInterval](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/HealthEngine/HealthController.cs#L22) real seconds by [HealthController](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/HealthEngine/HealthController.cs))
- [OnResumeDisease](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L35-L38) (is called when disease stages chain is being reversed back)

Currently active disease is represented by [ActiveDisease](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/ActiveDisease.cs) class. This class contains disease object itself and a time when this disease is starting to be active, so we can schedule any disease by creating [ActiveDisease](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/ActiveDisease.cs) with a time greater than the current game time. [ActiveDisease](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/ActiveDisease.cs) class also contains methods to invert stages chain and invert them back. Treatment actions from [Treatment](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/Fluent/IStageTreatmentNode.cs#L6) fluent node [have access](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/Fluent/IStageTreatmentConsumableAction.cs#L10-L12) to **ActiveDisease** object, so chain inversion and dis-inversion can be done within those **Actions**.\
If disease healing is started, [TreatedStage](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/ActiveDisease.cs#L90) property of **ActiveDisease** class will contain [DiseaseStage](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Stages/DiseaseStage.cs) that is currently being treated. If disease treatment fails or no treatment is going on, [TreatedStage](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/ActiveDisease.cs#L90) property will be **null**. If disease treatment is over, [IsTreated](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/ActiveDisease.cs#L92) property will be set to **true**.
Any disease stage can have [SelfHealChance](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/DiseaseStage.cs#L30). In this case (if chance of self-heal is happened -- see [Probabilities](https://github.com/vagrod/zara/wiki/Handling-Probabilities)) disease will disappear after this stage regardless of presence of another stages.

Player can have more than one disease. In this case, disease effects are being combined.

- [Consumables (pills) Treatment](https://github.com/vagrod/zara/wiki/Consumables-(pills)-Treatment)
- [Appliances (injections) Treatment](https://github.com/vagrod/zara/wiki/Appliances-(injections)-Treatment)

If you implementing some custom treatment logic, without using [ConsumableTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatment.cs), [ApplianceTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatment.cs), [ApplianceTimedTreatmentNode](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatmentNode.cs) or [ConsumableTimedTreatmentNode](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatmentNode.cs), be sure to call [ActiveDisease.DeclareDiseaseTreated](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/ActiveDisease.cs#L206-L210) method when the treatment is finished.

If disease should be treated with appliances, disease [Stages](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L26) must be initialized in override [InitializeWithInjury](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L45-L48) method, not in constructor. In a constructor in this case must be initialized two properties: [Name](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L24) of a disease and [RequiresBodyPart](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L28) = **true**.

```csharp
public VenomPoisoning()
{
    Name = "VenomPoisoning";
    RequiresBodyPart = true;
}
...
public override void InitializeWithInjury(BodyParts initialInjury)
{
    BodyPart = initialInjury;

    // Describe treatment for each stage
    _progressingStageTreatment = new ApplianceTimedTreatmentNode(DiseaseLevels.Progressing,
        new ApplianceTimedTreatment(initialInjury, InventoryController.MedicalItems.SuctionPump),
        new ApplianceTimedTreatment(null, InventoryController.MedicalItems.AntiVenomSyringe)
    );
    _worryingStageTreatment = new ApplianceTimedTreatmentNode(DiseaseLevels.Worrying,
        new ApplianceTimedTreatment(initialInjury, InventoryController.MedicalItems.SuctionPump),
        new ApplianceTimedTreatment(null, InventoryController.MedicalItems.AntiVenomSyringe, 60, 2)
    );
    _criticalingStageTreatment = new ApplianceTimedTreatmentNode(DiseaseLevels.Critical,
        new ApplianceTimedTreatment(initialInjury, InventoryController.MedicalItems.SuctionPump),
        new ApplianceTimedTreatment(null, InventoryController.MedicalItems.AntiVenomSyringe, 60, 3)
    );

            
    Stages = new List<DiseaseStage>(new[]
...
```

If disease should be treated with consumables, [Stages](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L26) must be initialized in a constructor, as well as [Name](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L24).
```csharp
public Flu()
{
    // Describe treatment for each stage
    _initialStageTreatment = new ConsumableTimedTreatment(DiseaseLevels.InitialStage, MedicalConsumablesGroup.OseltamivirGroup);
    _progressingStageTreatment = new ConsumableTimedTreatment(DiseaseLevels.Progressing, MedicalConsumablesGroup.OseltamivirGroup, 60, 3);
    _worryingStageTreatment = new ConsumableTimedTreatmentNode(DiseaseLevels.Worrying,
        new ConsumableTimedTreatment(MedicalConsumablesGroup.OseltamivirGroup, 90, 3),
        new ConsumableTimedTreatment(MedicalConsumablesGroup.AntibioticGroup, 90, 3)
    );
    _criticalingStageTreatment = new ConsumableTimedTreatmentNode(DiseaseLevels.Critical,
        new ConsumableTimedTreatment(MedicalConsumablesGroup.OseltamivirGroup, 90, 4),
        new ConsumableTimedTreatment(MedicalConsumablesGroup.AntibioticGroup, 90, 4)
    );

    Name = "Flu";
    Stages = new List<DiseaseStage>(new[]
...
```