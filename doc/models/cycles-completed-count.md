
# Cycles Completed Count

An object containing the count of completed payment cycles by status.

*This model accepts additional fields of type object.*

## Structure

`CyclesCompletedCount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Paid` | `int?` | Optional | The number of payment cycles that have status PAID. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CyclesCompletedCount cyclesCompletedCount = new CyclesCompletedCount
{
    Paid = 158,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

