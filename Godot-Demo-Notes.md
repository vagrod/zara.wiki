[Godot demo](https://github.com/vagrod/zara/tree/master/zara-demo-godot) shows an example how you can use Zara in your Godot project.

![ZaraEngine Godot Demo](http://imw.su/godot-demo.png)

This example uses the [Player node](https://github.com/vagrod/zara/blob/master/zara-demo-godot/src/Player/PlayerNode.cs) that implements the [IGameController](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/IGameController.cs) interface directly (just like in [Unity demo](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)). Here we [initialize our weather](https://github.com/vagrod/zara/blob/master/zara-demo-godot/src/Player/PlayerNode.cs#L59-L66), setting up our game time and [updating it](https://github.com/vagrod/zara/blob/master/zara-demo-godot/src/Player/PlayerNode.cs#L76-L83). And of course we're initializing Zara randomizer [here](https://github.com/vagrod/zara/blob/master/zara-demo-godot/src/Player/PlayerNode.cs#L44).

In our [Startup](https://github.com/vagrod/zara/blob/master/zara-demo-godot/src/Startup.cs) scene we pass our player object to our [GUI overlay](https://github.com/vagrod/zara/blob/master/zara-demo-godot/src/GUI.cs) for it to handle stats update on a screen.

The project was created and tested on Godot-mono stable build. Project (csproj) file [links Zara code](https://github.com/vagrod/zara/blob/master/zara-demo-godot/zara-demo-godot.csproj#L27-L29) from the unity demo folder.