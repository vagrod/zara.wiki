_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

More about injuries [here](https://github.com/vagrod/zara/wiki/Injuries)

To spawn any injury, you need to call
```csharp
var timeWhenBecomeActive = _gc.WorldTime.Value;
var bodyPart = BodyParts.LeftForearm;

// Any injury that is a descendant of the InjuryBase class
_gc.Health.Status.ActiveInjuries.Add(new ZaraEngine.Injuries.ActiveInjury(_gc, typeof(ZaraEngine.Injuries.LightCut), bodyPart, timeWhenBecomeActive));
```