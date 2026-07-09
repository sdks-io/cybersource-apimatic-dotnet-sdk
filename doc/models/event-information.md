
# Event Information

*This model accepts additional fields of type object.*

## Structure

`EventInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Date` | `string` | Optional | The date of the event. |
| `Type` | `string` | Optional | The type of the event. |
| `TotalTickets` | `string` | Optional | The total number of tickets for the event. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EventInformation eventInformation = new EventInformation
{
    Date = "date4",
    Type = "type2",
    TotalTickets = "totalTickets2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

