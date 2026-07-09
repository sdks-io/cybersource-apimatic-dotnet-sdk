
# Plan Information 9

*This model accepts additional fields of type object.*

## Structure

`PlanInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Plan code<br><br>**Constraints**: *Maximum Length*: `10` |
| `Name` | `string` | Optional | Plan name<br><br>**Constraints**: *Maximum Length*: `100` |
| `BillingPeriod` | [`BillingPeriod`](../../doc/models/billing-period.md) | Optional | Billing Frequency |
| `BillingCycles` | [`BillingCycles5`](../../doc/models/billing-cycles-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PlanInformation9 planInformation9 = new PlanInformation9
{
    Code = "code2",
    Name = "name4",
    BillingPeriod = new BillingPeriod
    {
        Length = "length6",
        Unit = "unit2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillingCycles = new BillingCycles5
    {
        Total = "total8",
        Current = "current2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

