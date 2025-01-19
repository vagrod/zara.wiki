[This example](https://github.com/vagrod/zara/tree/master/zara-demo-cryengine) demonstrates the basic set up you need to start using Zara in your CRYENGINE project.

![CRYENGINE Zara Demo](https://github.com/user-attachments/assets/aba95567-0732-47e7-86d9-f47082d591d3)

---
**IMPORTANT:**
After downloading the demo, generate VisualStudio solution/project files, and after that do the following:
- Open Game.csproj file
- Locate the closing *ItemGroup* tag
- Add the following snippet to the next line:
```
<ItemGroup>
  <Compile Include="..\..\..\zara-demo-unity\Assets\Zara\**\*.cs">
    <Link>Zara\%(RecursiveDir)%(FileName)%(Extension)</Link>
  </Compile>
</ItemGroup>
```

This will reference Zara engine files from Unity demo.

-- OR --

You can download Zara from the [Releases](https://github.com/vagrod/zara/releases) page and copy Zara folder from the archive to the `...\zara-demo-cryengine\Code\Game` location, open VisualStudio and add Zara folder manually to the project.

After that you can build the solution and run the demo.

---

Similarly to the [.Net Core demo](https://github.com/vagrod/zara/wiki/.NetCore-Demo-Notes), this demo uses [Person](https://github.com/vagrod/zara/blob/master/zara-demo-cryengine/Code/Game/Person.cs) class and [IPerson](https://github.com/vagrod/zara/blob/master/zara-demo-cryengine/Code/Game/IPerson.cs) interface.\
In a [component](https://github.com/vagrod/zara/blob/master/zara-demo-cryengine/Code/Game/PersonEntity.cs), we declare and create our [Zara instance](https://github.com/vagrod/zara/blob/master/zara-demo-cryengine/Code/Game/PersonEntity.cs#L35), configure the weather, initialize our in-game time.\
After that, on [Update](https://github.com/vagrod/zara/blob/master/zara-demo-cryengine/Code/Game/PersonEntity.cs#L54) we're updating our game time and displaying health stats on a screen.

And not forgetting to initialize Zara randomizer, [here](https://github.com/vagrod/zara/blob/master/zara-demo-cryengine/Code/Game/Game.cs#L45).