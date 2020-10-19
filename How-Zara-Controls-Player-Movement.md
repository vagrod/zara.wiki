Zara will trigger the 
- **MovementSpeedChange**
- **ApplyMovementSpeedDelta**
- **ReportLimpingState**

[events](https://github.com/vagrod/zara/wiki/Handling-Zara-Events) to notify outside game that player's movement should be altered.
These changes should affect your [IPlayerStatus](https://github.com/vagrod/zara/wiki/Setting-Up-Player-Status) object:
- **MovementSpeedChange** sets new run, walk and crouch speed (if not null; if null -- no change)
- **ApplyMovementSpeedDelta** adds delta to the existing run, walk and crouch speed (if not null; if null -- no change)
- **ReportLimpingState** should set **IPlayerStatus.IsLimping** property
