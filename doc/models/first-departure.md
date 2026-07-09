
# First Departure

*This model accepts additional fields of type object.*

## Structure

`FirstDeparture`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Country` | `string` | Optional | Country of first departure on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `Locality` | `string` | Optional | City of first departure on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `Latitude` | `string` | Optional | Latitude of first departure on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Longitude` | `string` | Optional | Longitude of first departure on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

FirstDeparture firstDeparture = new FirstDeparture
{
    Country = "country2",
    Locality = "locality8",
    Latitude = "latitude2",
    Longitude = "longitude2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

