
# Order Information 7

*This model accepts additional fields of type object.*

## Structure

`OrderInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails10`](../../doc/models/amount-details-10.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails5`](../../doc/models/invoice-details-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation7 orderInformation7 = new OrderInformation7
{
    AmountDetails = new AmountDetails10
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        ProcessorTransactionFee = "processorTransactionFee0",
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

