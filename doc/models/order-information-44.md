
# Order Information 44

*This model accepts additional fields of type object.*

## Structure

`OrderInformation44`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails42`](../../doc/models/amount-details-42.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation44 orderInformation44 = new OrderInformation44
{
    AmountDetails = new AmountDetails42
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        SettlementAmount = "settlementAmount0",
        SettlementCurrency = "settlementCurrency8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

