
# Plan Information 2

*This model accepts additional fields of type object.*

## Structure

`PlanInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Plan code<br><br>**Constraints**: *Maximum Length*: `10` |
| `Status` | `string` | Optional | Plan Status:<br><br>- `DRAFT`<br>- `ACTIVE`<br>- `INACTIVE` |
| `Name` | `string` | Optional | Plan name<br><br>**Constraints**: *Maximum Length*: `100` |
| `Description` | `string` | Optional | Plan description<br><br>**Constraints**: *Maximum Length*: `255` |
| `BillingPeriod` | [`BillingPeriod`](../../doc/models/billing-period.md) | Optional | Billing Frequency |
| `BillingCycles` | [`BillingCycles1`](../../doc/models/billing-cycles-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PlanInformation2 planInformation2 = new PlanInformation2
{
    Code = "code6",
    Status = "status0",
    Name = "name8",
    Description = "description8",
    BillingPeriod = new BillingPeriod
    {
        Length = "length6",
        Unit = "unit2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

