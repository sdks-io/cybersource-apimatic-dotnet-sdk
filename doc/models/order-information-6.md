
# Order Information 6

*This model accepts additional fields of type object.*

## Structure

`OrderInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails9`](../../doc/models/amount-details-9.md) | Optional | - |
| `BillTo` | [`BillTo2`](../../doc/models/bill-to-2.md) | Optional | - |
| `ShipTo` | [`ShipTo2`](../../doc/models/ship-to-2.md) | Optional | - |
| `LineItems` | [`List<LineItem3>`](../../doc/models/line-item-3.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails4`](../../doc/models/invoice-details-4.md) | Optional | - |
| `ShippingDetails` | [`ShippingDetails1`](../../doc/models/shipping-details-1.md) | Optional | Contains shipping details information for Klarna Advantage Plus Capture transactions. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation6 orderInformation6 = new OrderInformation6
{
    AmountDetails = new AmountDetails9
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        DiscountAmount = "discountAmount2",
        DutyAmount = "dutyAmount2",
        GratuityAmount = "gratuityAmount4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo2
    {
        Title = "title4",
        FirstName = "firstName4",
        MiddleName = "middleName6",
        LastName = "lastName2",
        Company = new Company
        {
            Name = "name0",
            Address1 = "address18",
            Address2 = "address22",
            Locality = "locality0",
            AdministrativeArea = "administrativeArea6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo2
    {
        AdministrativeArea = "administrativeArea0",
        Country = "country8",
        PostalCode = "postalCode6",
        Email = "email2",
        County = "county8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem3>
    {
        new LineItem3
        {
            ProductCode = "productCode4",
            ProductName = "productName8",
            ProductSku = "productSku8",
            Quantity = 132,
            UnitPrice = "unitPrice8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem3
        {
            ProductCode = "productCode4",
            ProductName = "productName8",
            ProductSku = "productSku8",
            Quantity = 132,
            UnitPrice = "unitPrice8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    InvoiceDetails = new InvoiceDetails4
    {
        PurchaseOrderNumber = "purchaseOrderNumber8",
        PurchaseOrderDate = "purchaseOrderDate4",
        PurchaseContactName = "purchaseContactName4",
        Taxable = false,
        VatInvoiceReferenceNumber = "vatInvoiceReferenceNumber4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

