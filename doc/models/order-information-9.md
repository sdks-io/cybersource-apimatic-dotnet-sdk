
# Order Information 9

*This model accepts additional fields of type object.*

## Structure

`OrderInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails12`](../../doc/models/amount-details-12.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails5`](../../doc/models/invoice-details-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation9 orderInformation9 = new OrderInformation9
{
    AmountDetails = new AmountDetails12
    {
        CashbackAmount = "cashbackAmount6",
        SettlementAmount = "settlementAmount0",
        SettlementCurrency = "settlementCurrency8",
        ExchangeRate = "exchangeRate6",
        ForeignAmount = "foreignAmount8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InvoiceDetails = new InvoiceDetails5
    {
        Level3TransmissionStatus = "level3TransmissionStatus4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

