In order to work correctly, Zara must know two things from "outside":
1. Player state
2. Weather state


So, first thing we should do is to implement two interfaces:

[ZaraEngine.Player.IPlayerStatus](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/Player/IPlayerStatus.cs) and [ZaraEngine.IWeatherDescription](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/IWeatherDescription.cs)

[How To Set Up PlayerStatus Class](https://github.com/vagrod/zara/wiki/Setting-Up-Player-Status)

[How To Set Up WeatherDescription Class](https://github.com/vagrod/zara/wiki/Setting-Up-Weather-Desctiption)


After that we need to create an implementation of [IGameController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/IGameController.cs) interface, as it shown [here](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)


After that we can easily access character's health with `_health` field, inventory with `_inventory` field, clothes and appliances with `_body` field -- and use it in the game how we want.

The next step is to subscribe to Zara events in order to know what's happening with your character (is he got sick, is he died, is he tired, is he carrying too much and so on): [Subscribing To Zara Events](https://github.com/vagrod/zara/wiki/Handling-Zara-Events)