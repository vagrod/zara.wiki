[IWeatherDescription](https://github.com/vagrod/zara/blob/master/zara-demo-unity/Assets/Zara/IWeatherDescription.cs) interface provides Zara with information about player's surroundings. Three properties from the "outside" Zara is interested in: `Temperature (degrees C)`, `Wind Speed (meters per second)` and `Rain Intensity (0..1)`. If your game does not have weather, leave those at 25C, 0, 0.

Below is a simplest implementation of `IWeatherDescription`:

``` csharp
using ZaraEngine;

public class WeatherDescription : IWeatherDescription 
{

    private float _rainIntensity;
    private float _temperature;
    private float _windSpeed;

    public float RainIntensity => _rainIntensity;
    public float Temperature => _temperature;
    public float WindSpeed => _windSpeed;

    public void SetRainIntensity(float value){
        _rainIntensity = value;
    }

    public void SetTemperature(float value){
        _temperature = value;
    }

    public void SetWindSpeed(float value){
        _windSpeed = value;
    }

}
```