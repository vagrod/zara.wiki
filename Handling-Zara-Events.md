In order to subscribe to Zara events, you need to implement [ZaraEngine.IZaraEventsListener](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Events.cs#L9-L59) interface.\
It contains dozens of methods, and you can attach any custom logic to them.\
If you want Zara to be in control of player's movement speed, use `MovementSpeedChange`, `ApplyMovementSpeedDelta` and `ReportLimpingState` events as described [here](https://github.com/vagrod/zara/wiki/How-Zara-Controls-Player-Movement).

After implementing the interface, you need to subscribe to the engine in order to receive events:

`var subscriberId = ZaraEngine.Events.Subscribe(subscriber);`

Assuming `subscriber` is a class that implements `IZaraEventsListener`.

With `subscriberId` you can unsubscribe this instance from receiving events:

`ZaraEngine.Events.Unsubscribe(subscriberId);`

In a [multi-person scenario](https://github.com/vagrod/zara/wiki/.NetCore-Demo-Notes), every registered handler will receive events **from all** Zara instances, so check `sender` argument to distinguish between them.