In order to subscribe to Zara events, you need to implement `ZaraEngine.IZaraEventsListener` interface.
It contains dozens of methods, and you can attach any custom logic to them.

After implementing the interface, you need to subscribe to the engine in order to receive events:

`var subscriberId = ZaraEngine.Events.Subscribe(subscriber);`

Assuming `subscriber` is a class that implements `IZaraEventsListener`.

With `subscriberId` you can unsubscribe this instance from receiving events:

`ZaraEngine.Events.Unsubscribe(subscriberId);`