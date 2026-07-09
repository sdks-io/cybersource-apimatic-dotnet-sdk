
# Order Information 55

*This model accepts additional fields of type object.*

## Structure

`OrderInformation55`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails54`](../../doc/models/amount-details-54.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation55 orderInformation55 = new OrderInformation55
{
    AmountDetails = new AmountDetails54
    {
        BillingAmount = "billingAmount4",
        SetupFee = "setupFee0",
        Surcharge = new Surcharge3
        {
            Amount = "amount6",
            Description = "description4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

