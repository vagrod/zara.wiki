# Treatment with single type of appliance

To describe disease treatment by a single type of appliance (like _SyringeOfAntiVenom_), [ApplianceTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatment.cs) class is used. It takes level of seriousness that will be treated by this instance, body part, appliance name (commonly, from [InventoryController.MedicalItems](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Inventory/InventoryController.cs#L107-L133)), timing and count from a constructor. If appliance should be taken only once, you can omit two last parameters.
For example:
``` csharp
new ApplianceTimedTreatment(DiseaseLevels.InitialStage, null, InventoryController.MedicalItems.SyrinveOfEpinephrine, 60, 3)
```
This code example means that to treat this stage, player needs to apply _SyrinveOfEpinephrine_ every `60` game minutes (plus-minus `20` minutes margin) `3` times.
If body part is not set, every given appliance applying will count. If body part is set, appliance must be applied to a given body part in order to count. If appliance should be applied only once, you can omit two last parameters.

```csharp
// Suction Pump appliance with a specific body part 
new ApplianceTimedTreatment(bodyPart, InventoryController.MedicalItems.SuctionPump)
```
```csharp
// Syringe of Anti-Venom anywhere
new ApplianceTimedTreatment(null, InventoryController.MedicalItems.AntiVenomSyringe, 60, 2)
```

# Treatment with multiple types of appliances

To describe treatment that includes mix of a different types of "pills", [ApplianceTimedTreatmentNode](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatmentNode.cs) class is used.
This class takes level of seriousness that will be treated by this instance, an array of [ApplianceTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatment.cs) instances in a constructor, and will declare disease as healed only if all of [ApplianceTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatment.cs) rules are satisfied.\
Notice that for [ApplianceTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatment.cs) in this case level of seriousness is not passed, all [ApplianceTimedTreatment](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatment.cs) instances will inherit it from parent [ApplianceTimedTreatmentNode](https://github.com/vagrod/zara/blob/master/zara-demo/Assets/Zara/Diseases/Treatment/ApplianceTimedTreatmentNode.cs).
For example, this code describes treatment with _SuctionPump_ and _SyringeOfAntiVenom_ the a same time:
```csharp
_worryingStageTreatment = new ApplianceTimedTreatmentNode(
    new ApplianceTimedTreatment(bodyPart, InventoryController.MedicalItems.SuctionPump),
    new ApplianceTimedTreatment(null, InventoryController.MedicalItems.AntiVenomSyringe, 60, 2)
);
```
This code example means that to treat this stage, player should use _SuctionPump_ tool on a body part that caused blood poisoning, and then make anti-venom injection anywhere -- two times, second time `60` minutes later.

No matter, what class will you use, you should pass its **OnApplianceTaken** method to a [WithAppliance](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/Fluent/IStageTreatmentConsumableAction.cs#L12) method of a [Treatment](https://github.com/vagrod/zara/blob/72fba2f09dfcb961a88398cc4bbcf3cb3dc9a269/zara-demo/Assets/Zara/Diseases/Stages/Fluent/IStageTreatmentNode.cs#L6) fluent node.
``` csharp
.Treatment
    .WithAppliance(_worryingStageTreatment.OnApplianceTaken)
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