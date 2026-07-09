
# Order Information 52

*This model accepts additional fields of type object.*

## Structure

`OrderInformation52`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails51`](../../doc/models/amount-details-51.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation52 orderInformation52 = new OrderInformation52
{
    AmountDetails = new AmountDetails51
    {
        Currency = "currency0",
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

