_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about diseases [here](https://github.com/vagrod/zara/wiki/Diseases)

To spawn any disease, you need to call
```csharp
var disease = new ZaraEngine.Diseases.Flu(); // any disease that is a descendant of the DiseaseDefinitionBase
var timeWhenBecomeActive = _gc.WorldTime.Value;

_gc.Health.Status.ActiveDiseases.Add(new ZaraEngine.Diseases.ActiveDisease(_gc, disease, timeWhenBecomeActive));
```

If disease requires a bodypart to be present ([RequiresBodyPart](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Diseases/DiseaseDefinitionBase.cs#L28)=**true**), you need to create [ActiveInjury](https://github.com/vagrod/zara/wiki/How-To-Spawn-an_Injury) as well and link them:
``` csharp
var disease = new ZaraEngine.Diseases.VenomPoisoning();
var timeWhenBecomeActive = _gc.WorldTime.Value;
var injuryThatCausedDesease = new ZaraEngine.Injuries.ActiveInjury(_gc, typeof(ZaraEngine.Injuries.LightCut), BodyParts.LeftForearm, timeWhenBecomeActive);

_gc.Health.Status.ActiveDiseases.Add(new ZaraEngine.Diseases.ActiveDisease(_gc, disease, timeWhenBecomeActive));

// Don't forget to add this injury to your health state as well
_gc.Hhealth.Status.ActiveInjuries.Add(injuryThatCausedDesease);
```