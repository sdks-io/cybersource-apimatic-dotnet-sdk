
# Order Information 48

*This model accepts additional fields of type object.*

## Structure

`OrderInformation48`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails47`](../../doc/models/amount-details-47.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation48 orderInformation48 = new OrderInformation48
{
    AmountDetails = new AmountDetails47
    {
        Currency = "currency0",
        BillingAmount = "billingAmount4",
        SetupFee = "setupFee0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

