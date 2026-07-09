
# Order Information 14

*This model accepts additional fields of type object.*

## Structure

`OrderInformation14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails5`](../../doc/models/amount-details-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation14 orderInformation14 = new OrderInformation14
{
    AmountDetails = new AmountDetails5
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

