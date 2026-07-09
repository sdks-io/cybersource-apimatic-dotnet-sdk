
# Travel

*This model accepts additional fields of type object.*

## Structure

`Travel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActualFinalDestination` | [`ActualFinalDestination`](../../doc/models/actual-final-destination.md) | Optional | - |
| `FirstDeparture` | [`FirstDeparture`](../../doc/models/first-departure.md) | Optional | - |
| `FirstDestination` | [`FirstDestination`](../../doc/models/first-destination.md) | Optional | - |
| `LastDestination` | [`LastDestination`](../../doc/models/last-destination.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Travel travel = new Travel
{
    ActualFinalDestination = new ActualFinalDestination
    {
        Country = "country6",
        Locality = "locality2",
        Latitude = "latitude4",
        Longitude = "longitude6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    FirstDeparture = new FirstDeparture
    {
        Country = "country2",
        Locality = "locality8",
        Latitude = "latitude2",
        Longitude = "longitude2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    FirstDestination = new FirstDestination
    {
        Country = "country6",
        Locality = "locality2",
        Latitude = "latitude4",
        Longitude = "longitude6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LastDestination = new LastDestination
    {
        Country = "country4",
        Locality = "locality0",
        Latitude = "latitude4",
        Longitude = "longitude4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

