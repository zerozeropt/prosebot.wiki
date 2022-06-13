# Weather Vocabulary

## Entities

### Weather types

```
Example usage:
1. {types.main}
2. {types.description}
```

|Entities|Description|
|--------|-----------|
|types|Types of weather|


|Property|Description|
|--------|-----------|
|main|One of the following: "Atmosphere" (7\[0-9\]\[0-9\]), "Clear" (800), "Clouds" (80\[1-4\]), "Rain"/"Drizzle" (5\[0-9\]\[0-9\]), "Snow" (6\[0-9\]\[0-9\]) and "Thunderstorm" (2\[0-9\]\[0-9\]).|
|description|Full description of the weather|



### Main values

```
Example usage:
1. The current temperature in the city is {main.temperature}º, the maximum and minimum values for the day are {main.max_temperature}º and {main.min_temperature}º.<br>The humidity and pressure values are {main.humidity}% and {main.pressure}hPa, respectively.
```

|Entities|Description|
|--------|-----------|
|main|Main values of temperature, pressure and humidity|

|Properties|Description|
|----------|-----------|
|temperature|Current temperature (ºC)|
|min_temperature|Minimum temperature (ºC)|
|max_temperature|Maximum temperature (ºC)|
|pressure|Atmospheric pressure (hPa)|
|humidity|Humidity (%)|



### Wind values

```
Example usage:
1. Wind blowing at a speed of {wind.speed}m/s and with a direction of {wind.degree}º.
```

|Entities|Description|
|--------|-----------|
|wind|Wind values of speed and direction|


|Property|Description|
|--------|-----------|
|speed|Wind velocity (m/s)|
|degree|Wind direction (º)|


### Clouds values

```
Example usage:
1. A percentage of {clouds.percentage}% of clouds in the sky.
```
|Entities|Description|
|--------|-----------|
|clouds|Clouds values|


|Property|Description|
|--------|-----------|
|percentage|Percentage of clouds in the sky (cloudiness)|


### #Arg

```
#arg: 

Example usage:
So it's been a pretty {template.temperature%main} day.

"temperature": [
    {
        "text": "hot",
        "condition": "#arg.is_hot"
    },
    {
        "text": "cold",
        "condition": "#arg.is_cold"
    },
    {
        "text": "mild",
        "condition": "#arg.is_neutral"
    }
]
```
_#arg_ is a special case for an entity passed by argument in the template hierarchy. It can represent either of the previous entities depending on the context, making it possible to reuse the same template definition with different entity types.
In the example above _main_ is passed by argument to the _temperature_ template.

```
So it's been a pretty {template.temperature%main} day.

arg.is_hot => main.is_hot
arg.is_cold => main.is_cold
arg.is_neutral => main.is_neutral
```

## Properties

### Properties for texts

#### String

```
Example usage:
In the city of {city}, in {country}, {template.weather%types}.
```

|Name|Description|
|----|-----------|
|city|Name of the city|
|country|Country's name or initials|
|clouds|Name of the clouds object|
|main|Name of the main object|
|types|Name of the types object|
|wind|Name of the wind object|

### Properties for conditions

#### Boolean

|Property|Type|Description|
|--------|----|-----------|
|#arg.is_atmosphere|Weather types|**true** if the weather type is "Atmosphere" or the code number 7\[0-9\]\[0-9\], **false** otherwise|
|#arg.is_clear|Weather types|**true** if the weather type is "Clear" or the code number 800, **false** otherwise|
|#arg.is_cloudy|Weather types|**true** if the weather type is "Clouds" or the code number 80\[1-4\], **false** otherwise|
|#arg.is_cold|Main values|**true** if _temperature_ <= 10, _max_temperature_ <= 15 and _min_temperature_ <= 5, **false** otherwise|
|#arg.is_hot|Main values|**true** if _temperature_ >= 20, _max_temperature_ >= 25 and _min_temperature_ >= 10, **false** otherwise|
|#arg.is_neutral|Main values|**true** if is neither cold nor hot, **false** otherwise|
|#arg.is_rainy|Weather types|**true** if the weather type is "Rain", "Drizzle" or the code number 5\[0-9\]\[0-9\], **false** otherwise|
|#arg.is_snowy|Weather types|**true** if the weather type is "Snow" or the code number 6\[0-9\]\[0-9\], **false** otherwise|
|#arg.is_stormy|Weather types|**true** if the weather type is "Thunderstorm" or the code number 2\[0-9\]\[0-9\], **false** otherwise|





