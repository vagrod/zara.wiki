# Treatment with single type of medical consumables

To describe disease treatment by a single type of "pills" (like [OseltamivirGroup](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Inventory/MedicalConsumablesGroup.cs#L18)), [ConsumableTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatment.cs) class is used. More on consumable groups [here](https://github.com/vagrod/zara/wiki/Inventory-Controller#medical-consumables-groups).\
It takes level of seriousness that is treated by this instance, medical consumables group (see [Inventory Engine](https://github.com/vagrod/zara/wiki/Inventory-Controller)), timing and count from a constructor. If consumable should be taken only once, you can omit two last parameters.
For example:
``` csharp
_progressingStageTreatment = new ConsumableTimedTreatment(DiseaseLevels.Progressing, MedicalConsumablesGroup.OseltamivirGroup, 60, 3);
```
This code example means that to treat this stage, player needs to consume anything from [OseltamivirGroup](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Inventory/MedicalConsumablesGroup.cs#L18) every `60` game minutes (plus-minus `20` minutes margin) `3` times.

# Treatment with multiple types of medical consumables

To describe treatment that includes mix of a different types of "pills", [ConsumableTimedTreatmentNode](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatmentNode.cs) class is used.
This class takes level of seriousness that is treated by this instance, and an array of [ConsumableTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatment.cs) instances in a constructor, and will declare disease as healed only if all of [ConsumableTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatment.cs) rules are satisfied.\
Notice that for [ConsumableTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatment.cs) in this case level of seriousness is not passed, all [ConsumableTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatment.cs) instances will inherit it from parent [ConsumableTimedTreatmentNode](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ConsumableTimedTreatmentNode.cs).
For example, this code describes treatment with [OseltamivirGroup](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Inventory/MedicalConsumablesGroup.cs#L18) and [AntibioticsGroup](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Inventory/MedicalConsumablesGroup.cs#L14) items the a same time:
``` csharp
_worryingStageTreatment = new ConsumableTimedTreatmentNode(DiseaseLevels.Worrying,
    new ConsumableTimedTreatment(MedicalConsumablesGroup.OseltamivirGroup, 90, 3),
    new ConsumableTimedTreatment(MedicalConsumablesGroup.AntibioticGroup, 80, 4)
);
```
This code example means that to treat this stage, player needs to consume anything from [OseltamivirGroup](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Inventory/MedicalConsumablesGroup.cs#L18) every `90` minutes `3` times AND anything from [AntibioticGroup](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Inventory/MedicalConsumablesGroup.cs#L14) every `80` minutes `4` times.

No matter, what class will you use, you should pass its **OnItemConsumed** method to a [WithConsumable](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/Fluent/IStageTreatmentConsumableAction.cs#L10) method of a [Treatment](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/Fluent/IStageTreatmentNode.cs#L6) fluent node.
``` csharp
.Treatment
    .WithConsumable(_worryingStageTreatment.OnItemConsumed)
...
```

Then on [OnResumeDisease](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L35-L38) override method of your disease class you should reset all the treatment nodes:
``` csharp
public override void OnResumeDisease()
{
    _initialStageTreatment.Reset();
    _progressingStageTreatment.Reset();
    _worryingStageTreatment.Reset();
    _criticalingStageTreatment.Reset();
...
```

And on [Check](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L30-L33) override method you should call **Check** method of all your treatment nodes:
``` csharp
public override void Check(ActiveDisease disease, IGameController gc)
{
    _initialStageTreatment.Check(disease, gc);
    _progressingStageTreatment.Check(disease, gc);
    _worryingStageTreatment.Check(disease, gc);
    _criticalingStageTreatment.Check(disease, gc);
...
```