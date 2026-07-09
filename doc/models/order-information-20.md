
# Order Information 20

*This model accepts additional fields of type object.*

## Structure

`OrderInformation20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails23`](../../doc/models/amount-details-23.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails12`](../../doc/models/invoice-details-12.md) | Optional | - |
| `BillTo` | [`BillTo7`](../../doc/models/bill-to-7.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation20 orderInformation20 = new OrderInformation20
{
    AmountDetails = new AmountDetails23
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        TotalMaxAmount = "totalMaxAmount8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InvoiceDetails = new InvoiceDetails12
    {
        ProductDescription = "productDescription6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo7
    {
        Address1 = "address16",
        Address2 = "address20",
        AdministrativeArea = "administrativeArea4",
        BuildingNumber = "buildingNumber8",
        Company = "company8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

