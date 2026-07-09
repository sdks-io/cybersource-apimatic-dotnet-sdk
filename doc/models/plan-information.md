
# Plan Information

*This model accepts additional fields of type object.*

## Structure

`PlanInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Plan code is an optional field, If not provided system generates and assign one<br><br>**Constraints**: *Maximum Length*: `10` |
| `Name` | `string` | Required | Plan name<br><br>**Constraints**: *Maximum Length*: `100` |
| `Description` | `string` | Optional | Plan description<br><br>**Constraints**: *Maximum Length*: `255` |
| `Status` | `string` | Optional | Plan Status:<br><br>- `DRAFT`<br>- `ACTIVE` (default) |
| `BillingPeriod` | [`BillingPeriod`](../../doc/models/billing-period.md) | Required | Billing Frequency |
| `BillingCycles` | [`BillingCycles`](../../doc/models/billing-cycles.md) | Optional | Number of times customer is going to be billed |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PlanInformation planInformation = new PlanInformation
{
    Name = "name4",
    BillingPeriod = new BillingPeriod
    {
        Length = "length6",
        Unit = "unit2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Code = "code2",
    Description = "description4",
    Status = "status6",
    BillingCycles = new BillingCycles
    {
        Total = "total8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

