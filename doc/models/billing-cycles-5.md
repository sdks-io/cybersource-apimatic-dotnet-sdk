
# Billing Cycles 5

*This model accepts additional fields of type object.*

## Structure

`BillingCycles5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Total` | `string` | Optional | Describe total number of billing cycles |
| `Current` | `string` | Optional | Current billing cycle |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillingCycles5 billingCycles5 = new BillingCycles5
{
    Total = "total4",
    Current = "current8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

