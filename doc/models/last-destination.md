
# Last Destination

*This model accepts additional fields of type object.*

## Structure

`LastDestination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Country` | `string` | Optional | Country of last destination on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `Locality` | `string` | Optional | City of last destination on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `Latitude` | `string` | Optional | Latitude of last destination on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Longitude` | `string` | Optional | Longitude of last destination on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

LastDestination lastDestination = new LastDestination
{
    Country = "country4",
    Locality = "locality0",
    Latitude = "latitude4",
    Longitude = "longitude4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

