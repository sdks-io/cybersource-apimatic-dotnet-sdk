
# Plan Information 11

*This model accepts additional fields of type object.*

## Structure

`PlanInformation11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillingCycles` | [`BillingCycles`](../../doc/models/billing-cycles.md) | Optional | Number of times customer is going to be billed |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PlanInformation11 planInformation11 = new PlanInformation11
{
    BillingCycles = new BillingCycles
    {
        Total = "total8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

