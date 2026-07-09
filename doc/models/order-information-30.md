
# Order Information 30

*This model accepts additional fields of type object.*

## Structure

`OrderInformation30`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails32`](../../doc/models/amount-details-32.md) | Optional | - |
| `BillTo` | [`BillTo14`](../../doc/models/bill-to-14.md) | Optional | - |
| `ShipTo` | [`ShipTo11`](../../doc/models/ship-to-11.md) | Optional | - |
| `LineItems` | [`List<LineItem9>`](../../doc/models/line-item-9.md) | Optional | **Constraints**: *Maximum Items*: `10` |
| `InvoiceDetails` | [`InvoiceDetails12`](../../doc/models/invoice-details-12.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation30 orderInformation30 = new OrderInformation30
{
    AmountDetails = new AmountDetails32
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        DiscountAmount = "discountAmount2",
        ShippingAmount = "shippingAmount6",
        ShippingDiscountAmount = "shippingDiscountAmount0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo14
    {
        Email = "email8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo11
    {
        FirstName = "firstName0",
        LastName = "lastName8",
        Address1 = "address12",
        Address2 = "address26",
        Locality = "locality4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem9>
    {
        new LineItem9
        {
            ProductName = "productName8",
            ProductDescription = "productDescription0",
            ProductSku = "productSku8",
            Quantity = 132,
            TypeOfSupply = "typeOfSupply8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem9
        {
            ProductName = "productName8",
            ProductDescription = "productDescription0",
            ProductSku = "productSku8",
            Quantity = 132,
            TypeOfSupply = "typeOfSupply8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    InvoiceDetails = new InvoiceDetails12
    {
        ProductDescription = "productDescription6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

