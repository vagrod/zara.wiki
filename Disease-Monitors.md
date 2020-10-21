Zara has disease monitors. These are nodes that analyze environment (temperature, humidity) and/or player state and/or player consumed items and trigger different diseases if needed.\
All disease monitors derive from **DiseaseMonitorBase** abstract base class which has virtual **Check** and **OnConsumeItem** methods.

**Check** method is being called by **HealthController** every **HealthUpdateInterval** real seconds.

**OnConsumeItem** method is getting called every time player eats something (call comes from **InventoryController** **TryUse** method -- see [Inventory Engine](https://github.com/vagrod/zara/wiki/Inventory-Controller)). 

Every disease monitor has access to a [IGameController](https://github.com/vagrod/zara/wiki/Setting-Up-Game-Controller) instance via local protected **_gc** variable. Using **IGameController**, monitor can look at any game node to decide whether or not it should trigger particular disease.\
To add a new disease monitor, describe it in a class that inherits **DiseaseMonitorBase**, override methods you need, then add its instance to **DiseaseMonitorsNode** class to a _**monitors** list in a class constructor. Be sure co correctly [save and load](https://github.com/vagrod/zara/wiki/State-Managing-(Save-and-Load)) its state.