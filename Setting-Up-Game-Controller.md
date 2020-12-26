`IGameController` interface provides Zara with access to the [player status](https://github.com/vagrod/zara/wiki/Setting-Up-Player-Status) and [weather description](https://github.com/vagrod/zara/wiki/Setting-Up-Weather-Desctiption).\
You can also look at `IGameController` this way: every `IGameController` instance represents a separate "person" with its own inventory, health, clothes and such (more on it [here](https://github.com/vagrod/zara/wiki/.NetCore-Demo-Notes)). 

We need to implement `IGameController` and initialize the engine from there (I'll be using Unity syntax here as an example):

``` csharp
public class GameController : MonoBehaviour, IGameController {

    private DateTime _dateTime;

    private PlayerStatus _player;

    private BodyStatusController _body;

    private WeatherDescription _weather;

    private HealthController _health;

    private InventoryController _inventory;

    private TimesOfDay _timeOfDay;

    void Start()
    {
        /* Zara Initialization code start =======>> */

        ZaraEngine.Helpers.InitializeRandomizer((a, b) => UnityEngine.Random.Range(a, b));

        _dateTime = DateTime.Now;
        _timeOfDay = TimesOfDay.Evening;
        _health = new HealthController(this);
        _body = new BodyStatusController(this);
        _weather = new WeatherDescription();
        _player = new PlayerStatus();
        _inventory = new InventoryController(this);

        _body.Initialize();
        _health.Initialize();

        /* <<======= Zara Initialization code end */
    }

    void Update()
    {
        /* These two calls are required by Zara */
        
        _body.Check(Time.deltaTime);
        _health.Check(Time.deltaTime);

        // Here should be your logic to progress _dateTime: Zara will not work if time is staying still
    }

#region IGameController Implementation -- Required by Zara

    public DateTime? WorldTime => _dateTime;

    public IPlayerStatus Player => _player;

    public BodyStatusController Body => _body;

    public IWeatherDescription Weather => _weather;

    public HealthController Health => _health;

    public InventoryController Inventory => _inventory;

    public TimesOfDay TimeOfDay => _timeOfDay;

#endregion
}
```

That's all. Zara is totally ready.
What is going on here?

`IGameController` provides Zara with information about current in-game time, player status and weather description, and also about couple of other interesting objects:

`BodyStatusController` - this object contains information about [clothes](https://github.com/vagrod/zara/wiki/Clothes) character is wearing, and [body appliances](https://github.com/vagrod/zara/wiki/How-To-Put-Bandages-and-Stuff) like bandages and splints. It also contains [warmth level score](https://github.com/vagrod/zara/wiki/What-Is-Warmth-Level-and-How-Is-It-Calculated) and controls player [sleep](https://github.com/vagrod/zara/wiki/How-To-Sleep)

`InventoryController`  - this object gives full access to character's [inventory](https://github.com/vagrod/zara/wiki/Inventory-Controller).

`HealthController`     - [health engine](https://github.com/vagrod/zara/wiki/Health-Controller). Contains information about current health status

`TimesOfDay`           - current time of day: is it morning, night, evening or day

`InitializeRandomizer` method gives the engine randomizer. You can use any of them, in this example it is using Unity's. It must be range-kind function that takes two floats and returns a random one between them.