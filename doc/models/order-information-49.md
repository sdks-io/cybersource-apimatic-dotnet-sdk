
# Order Information 49

*This model accepts additional fields of type object.*

## Structure

`OrderInformation49`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails48`](../../doc/models/amount-details-48.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation49 orderInformation49 = new OrderInformation49
{
    AmountDetails = new AmountDetails48
    {
        Currency = "currency0",
        BillingAmount = "billingAmount4",
        SetupFee = "setupFee0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

