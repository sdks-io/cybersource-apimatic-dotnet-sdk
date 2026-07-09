
# Travel Information 1

*This model accepts additional fields of type object.*

## Structure

`TravelInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Duration` | `string` | Optional | Duration for which the vehicle was rented or lodge/hotel was booked.<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TravelInformation1 travelInformation1 = new TravelInformation1
{
    Duration = "duration6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

