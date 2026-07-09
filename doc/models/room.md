
# Room

*This model accepts additional fields of type object.*

## Structure

`Room`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DailyRate` | `string` | Optional | Daily cost of the room.<br><br>**Constraints**: *Maximum Length*: `8` |
| `NumberOfNights` | `int?` | Optional | Number of nights billed at the rate specified by `travelInformation.lodging.room[].dailyRate`.<br><br>**Constraints**: `>= 1`, `<= 9999` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Room room = new Room
{
    DailyRate = "dailyRate0",
    NumberOfNights = 138,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

