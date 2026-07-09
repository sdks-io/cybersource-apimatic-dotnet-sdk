
# Plan Information 4

*This model accepts additional fields of type object.*

## Structure

`PlanInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Plan code is an optional field, If not provided system generates and assign one<br><br>**Constraints**: *Maximum Length*: `10` |
| `Name` | `string` | Optional | Plan name<br><br>**Constraints**: *Maximum Length*: `100` |
| `Description` | `string` | Optional | Plan description<br><br>**Constraints**: *Maximum Length*: `255` |
| `Status` | `string` | Optional | Updating to `DRAFT` is not allowed from `ACTIVE` and `INACTIVE` status.<br><br>Plan Status:<br><br>- `DRAFT`<br>- `ACTIVE`<br>- `INACTIVE` |
| `BillingPeriod` | [`BillingPeriod`](../../doc/models/billing-period.md) | Optional | Billing Frequency |
| `BillingCycles` | [`BillingCycles`](../../doc/models/billing-cycles.md) | Optional | Number of times customer is going to be billed |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PlanInformation4 planInformation4 = new PlanInformation4
{
    Code = "code6",
    Name = "name8",
    Description = "description8",
    Status = "status0",
    BillingPeriod = new BillingPeriod
    {
        Length = "length6",
        Unit = "unit2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

