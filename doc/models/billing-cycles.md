
# Billing Cycles

Number of times customer is going to be billed

*This model accepts additional fields of type object.*

## Structure

`BillingCycles`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Total` | `string` | Optional | Describe total number of billing cycles |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillingCycles billingCycles = new BillingCycles
{
    Total = "total8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

