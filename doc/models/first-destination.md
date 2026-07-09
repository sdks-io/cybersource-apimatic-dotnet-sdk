
# First Destination

*This model accepts additional fields of type object.*

## Structure

`FirstDestination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Country` | `string` | Optional | Country of first destination on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `Locality` | `string` | Optional | City of first destination on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `Latitude` | `string` | Optional | Latitude of first destination on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Longitude` | `string` | Optional | Longitude of first destination on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

FirstDestination firstDestination = new FirstDestination
{
    Country = "country6",
    Locality = "locality2",
    Latitude = "latitude4",
    Longitude = "longitude6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

