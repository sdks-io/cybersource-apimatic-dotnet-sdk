
# Order Information 24

*This model accepts additional fields of type object.*

## Structure

`OrderInformation24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails26`](../../doc/models/amount-details-26.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation24 orderInformation24 = new OrderInformation24
{
    AmountDetails = new AmountDetails26
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        SubTotalAmount = "subTotalAmount0",
        HandlingAmount = "handlingAmount2",
        ShippingAmount = "shippingAmount6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

