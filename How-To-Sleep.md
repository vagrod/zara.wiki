_All `_gc` references in these examples are instances of a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)_

To make player sleep, call this method:
``` csharp
var forHowManyGameHours = 6f;
var realSeconds = 4f;

_gc.Body.Sleep(forHowManyGameHours, realSeconds, WokeUpCallback, ProgressTimeMethod);

...

private void WokeUpCallback(){
    // Is called when sleeping is completed
}

private void ProgressTimeMethod(DateTime newTime){
    // Is called number of times while sleeping to progress game time in a big chunks
    _gc.SetWorldTime(newTime); // some method that will update _gc.WorldTime property
}

```

Time is progressing during the sleeping, and health checks are still made -- so character can die in a sleep from a disease or blood loss for example. Some [disease monitors](https://github.com/vagrod/zara/wiki/Disease-Monitors) are increasing chances of death when character is sleeping.

[Sleep](https://github.com/vagrod/zara/blob/0f3c54ea207305dae724a0e8fd9ae9b9f54a308f/zara-demo/Assets/Zara/Player/BodyStatusController.cs#L74) method will return **false** if player is not tired or cannot sleep because of the [disease](https://github.com/vagrod/zara/wiki/Diseases) or [medical agent](https://github.com/vagrod/zara/wiki/Medical-Agents) effects.