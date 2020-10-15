In order to work correctly, Zara must know two things from "outside":
1. Player state
2. Weather state


So, first thing we should do is to implement two interfaces:

`ZaraEngine.Player.IPlayerStatus` and `ZaraEngine.IWeatherDescription`

[How To Set Up PlayerStatus Class](https://github.com/vagrod/zara/wiki/Setting-Up-Player-Status)

[How To Set Up Weather Description Class](https://github.com/vagrod/zara/wiki/Setting-Up-Weather-Desctiption)


After that we need to create an implementation of `IGameController` interface, as it shown [here](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)


After that we can easily access character's health with `_health` field, inventory with '_inventory' field, clothes and appliances with '_body' field -- and use it in the game how we want.