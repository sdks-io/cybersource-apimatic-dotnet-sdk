
# Order Information 26

*This model accepts additional fields of type object.*

## Structure

`OrderInformation26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillTo` | [`BillTo12`](../../doc/models/bill-to-12.md) | Optional | - |
| `ShipTo` | [`ShipTo9`](../../doc/models/ship-to-9.md) | Optional | - |
| `AmountDetails` | [`AmountDetails28`](../../doc/models/amount-details-28.md) | Optional | - |
| `LineItems` | [`List<LineItem7>`](../../doc/models/line-item-7.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails15`](../../doc/models/invoice-details-15.md) | Optional | - |
| `ShippingDetails` | [`ShippingDetails5`](../../doc/models/shipping-details-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation26 orderInformation26 = new OrderInformation26
{
    BillTo = new BillTo12
    {
        Name = "name8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo9
    {
        Email = "email2",
        Title = "title0",
        FirstName = "firstName0",
        MiddleName = "middleName2",
        LastName = "lastName8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmountDetails = new AmountDetails28
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        DiscountAmount = "discountAmount2",
        TaxAmount = "taxAmount8",
        DutyAmount = "dutyAmount2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem7>
    {
        new LineItem7
        {
            ProductSku = "productSku8",
            ProductName = "productName8",
            Quantity = 132,
            UnitPrice = "unitPrice8",
            DiscountAmount = "discountAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    InvoiceDetails = new InvoiceDetails15
    {
        CostCenter = "costCenter6",
        ProductDescription = "productDescription6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

