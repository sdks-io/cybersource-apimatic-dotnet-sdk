
# Billing Cycles 1

*This model accepts additional fields of type object.*

## Structure

`BillingCycles1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Total` | `string` | Optional | Describe total number of billing cycles |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillingCycles1 billingCycles1 = new BillingCycles1
{
    Total = "total0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

