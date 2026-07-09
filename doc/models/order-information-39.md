
# Order Information 39

*This model accepts additional fields of type object.*

## Structure

`OrderInformation39`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails40`](../../doc/models/amount-details-40.md) | Optional | Contains `currency` and `totalAmount` for this order. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation39 orderInformation39 = new OrderInformation39
{
    AmountDetails = new AmountDetails40
    {
        Currency = "currency0",
        TotalAmount = "totalAmount4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

