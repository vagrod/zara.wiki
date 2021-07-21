Zara will trigger the 
- [MovementSpeedChange](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L56)
- [ApplyMovementSpeedDelta](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L57)
- [ReportLimpingState](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L58)

[events](https://github.com/vagrod/zara/wiki/Handling-Zara-Events) to notify outside game that player's movement should be altered.
These changes should affect your [IPlayerStatus](https://github.com/vagrod/zara/wiki/Setting-Up-Player-Status) object:
- **MovementSpeedChange** sets new run, walk and crouch speed (if not null; if null -- no change)
- **ApplyMovementSpeedDelta** adds delta to the existing run, walk and crouch speed (if not null; if null -- no change)
- **ReportLimpingState** should set [IPlayerStatus.IsLimping](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/IPlayerStatus.cs#L10) property

See [example from the demo](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/ZaraEventsListener.cs#L80-L108).\
If you want to change baseline movement values, do it [here](https://github.com/vagrod/zara/wiki/Player-speed).