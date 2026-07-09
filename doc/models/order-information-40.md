
# Order Information 40

*This model accepts additional fields of type object.*

## Structure

`OrderInformation40`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | [`Address`](../../doc/models/address.md) | Optional | Contains address information related to the order |
| `BillTo` | [`BillTo66`](../../doc/models/bill-to-66.md) | Optional | - |
| `ShipTo` | [`ShipTo29`](../../doc/models/ship-to-29.md) | Optional | Contains recipient shipping information. |
| `LineItems` | [`List<LineItem13>`](../../doc/models/line-item-13.md) | Optional | This array contains detailed information about individual products in the order. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation40 orderInformation40 = new OrderInformation40
{
    Address = new Address
    {
        Address1 = "address14",
        Address2 = "address28",
        Locality = "locality6",
        Country = "country0",
        AdministrativeArea = "administrativeArea2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo66
    {
        Address1 = "address16",
        Address2 = "address20",
        AdministrativeArea = "administrativeArea4",
        Country = "country2",
        Locality = "locality8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo29
    {
        Address1 = "address12",
        Address2 = "address26",
        AdministrativeArea = "administrativeArea0",
        Country = "country8",
        Locality = "locality4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem13>
    {
        new LineItem13
        {
            UnitPrice = "unitPrice8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem13
        {
            UnitPrice = "unitPrice8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

