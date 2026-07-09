
# Order Information 62

Contains all of the order-related fields, such as the amount and line item details.

*This model accepts additional fields of type object.*

## Structure

`OrderInformation62`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails62`](../../doc/models/amount-details-62.md) | Optional | Contains all of the amount-related fields. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation62 orderInformation62 = new OrderInformation62
{
    AmountDetails = new AmountDetails62
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

