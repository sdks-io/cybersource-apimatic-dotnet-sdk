
# Amount Details 54

*This model accepts additional fields of type object.*

## Structure

`AmountDetails54`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillingAmount` | `string` | Optional | Billing amount for the billing period.<br><br>**Constraints**: *Maximum Length*: `19` |
| `SetupFee` | `string` | Optional | Subscription setup fee<br><br>**Constraints**: *Maximum Length*: `19` |
| `Surcharge` | [`Surcharge3`](../../doc/models/surcharge-3.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails54 amountDetails54 = new AmountDetails54
{
    BillingAmount = "billingAmount2",
    SetupFee = "setupFee8",
    Surcharge = new Surcharge3
    {
        Amount = "amount6",
        Description = "description4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

