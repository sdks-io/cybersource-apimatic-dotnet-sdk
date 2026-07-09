
# Order Information 3

*This model accepts additional fields of type object.*

## Structure

`OrderInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails2`](../../doc/models/amount-details-2.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails3`](../../doc/models/invoice-details-3.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation3 orderInformation3 = new OrderInformation3
{
    AmountDetails = new AmountDetails2
    {
        TotalAmount = "totalAmount4",
        AuthorizedAmount = "authorizedAmount0",
        CashbackAmount = "cashbackAmount6",
        Currency = "currency0",
        SettlementAmount = "settlementAmount0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InvoiceDetails = new InvoiceDetails3
    {
        ProductId = "productId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

