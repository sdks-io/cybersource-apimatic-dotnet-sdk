
# Order Information 41

*This model accepts additional fields of type object.*

## Structure

`OrderInformation41`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillTo` | [`BillTo67`](../../doc/models/bill-to-67.md) | Optional | - |
| `ShipTo` | [`ShipTo30`](../../doc/models/ship-to-30.md) | Optional | - |
| `LineItems` | [`List<LineItem14>`](../../doc/models/line-item-14.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation41 orderInformation41 = new OrderInformation41
{
    BillTo = new BillTo67
    {
        Address1 = "address16",
        Country = "country2",
        Locality = "locality8",
        PostalCode = "postalCode0",
        Address2 = "address20",
        Address3 = "address38",
        Address4 = "address42",
        AdministrativeArea = "administrativeArea4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo30
    {
        Address1 = "address12",
        Country = "country8",
        Address2 = "address26",
        Address3 = "address34",
        Address4 = "address48",
        AdministrativeArea = "administrativeArea0",
        Locality = "locality4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem14>
    {
        new LineItem14
        {
            UnitPrice = "unitPrice8",
            Quantity = 132,
            ProductSku = "productSKU0",
            ProductRisk = "productRisk4",
            ProductName = "productName8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem14
        {
            UnitPrice = "unitPrice8",
            Quantity = 132,
            ProductSku = "productSKU0",
            ProductRisk = "productRisk4",
            ProductName = "productName8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

