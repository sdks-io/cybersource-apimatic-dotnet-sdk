
# Order Information 57

*This model accepts additional fields of type object.*

## Structure

`OrderInformation57`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillTo` | [`BillTo73`](../../doc/models/bill-to-73.md) | Optional | - |
| `ShipTo` | [`ShipTo33`](../../doc/models/ship-to-33.md) | Optional | - |
| `LineItems` | [`List<LineItem16>`](../../doc/models/line-item-16.md) | Optional | Transaction Line Item data. |
| `AmountDetails` | [`AmountDetails57`](../../doc/models/amount-details-57.md) | Optional | - |
| `ShippingDetails` | [`ShippingDetails9`](../../doc/models/shipping-details-9.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails19`](../../doc/models/invoice-details-19.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation57 orderInformation57 = new OrderInformation57
{
    BillTo = new BillTo73
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        MiddleName = "middleName6",
        NameSuffix = "nameSuffix8",
        Address1 = "address16",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo33
    {
        FirstName = "firstName0",
        LastName = "lastName8",
        Address1 = "address12",
        Address2 = "address26",
        Locality = "locality4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem16>
    {
        new LineItem16
        {
            ProductCode = "productCode4",
            ProductName = "productName8",
            ProductSku = "productSku8",
            TaxAmount = "taxAmount6",
            Quantity = 132,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem16
        {
            ProductCode = "productCode4",
            ProductName = "productName8",
            ProductSku = "productSku8",
            TaxAmount = "taxAmount6",
            Quantity = 132,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    AmountDetails = new AmountDetails57
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        TaxAmount = "taxAmount8",
        AuthorizedAmount = "authorizedAmount0",
        SettlementAmount = "settlementAmount0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShippingDetails = new ShippingDetails9
    {
        GiftWrap = false,
        ShippingMethod = "shippingMethod6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

