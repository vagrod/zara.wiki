[This demo](https://github.com/vagrod/zara/tree/master/zara-demo-flax) shows an example how you can use Zara in your Flax project.

![Zara Engine Flax Demo](https://github.com/user-attachments/assets/e6c6afab-622e-4d37-b096-afa8cf53253c)

This example uses the [PlayerActor](https://github.com/vagrod/zara/blob/master/zara-demo-flax/Source/Game/PlayerActor.cs) script that implements the [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller) interface directly (just like in [Unity demo](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller)). Here we [initialize our weather](https://github.com/vagrod/zara/blob/master/zara-demo-flax/Source/Game/PlayerActor.cs#L60-L62), setting up our game time and updating it. And of course we're [initializing Zara randomizer](https://github.com/vagrod/zara/blob/master/zara-demo-flax/Source/Game/PlayerActor.cs#L42).

In our [Overlay](https://github.com/vagrod/zara/blob/master/zara-demo-flax/Source/Game/Overlay.cs) script we [find our player](https://github.com/vagrod/zara/blob/master/zara-demo-flax/Source/Game/Overlay.cs#L30) object and using it to [update stats](https://github.com/vagrod/zara/blob/master/zara-demo-flax/Source/Game/Overlay.cs#L45-L71) on the screen.

---
**IMPORTANT!**

In order for this demo to work, you need to download Zara from [Releases](https://github.com/vagrod/zara/releases) page and put `Zara` folder from the archive to the `\Source\Game\` folder of this demo.

---