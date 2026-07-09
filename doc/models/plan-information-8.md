
# Plan Information 8

*This model accepts additional fields of type object.*

## Structure

`PlanInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillingPeriod` | [`BillingPeriod`](../../doc/models/billing-period.md) | Optional | Billing Frequency |
| `BillingCycles` | [`BillingCycles`](../../doc/models/billing-cycles.md) | Optional | Number of times customer is going to be billed |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PlanInformation8 planInformation8 = new PlanInformation8
{
    BillingPeriod = new BillingPeriod
    {
        Length = "length6",
        Unit = "unit2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillingCycles = new BillingCycles
    {
        Total = "total8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

