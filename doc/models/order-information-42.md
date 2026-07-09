
# Order Information 42

*This model accepts additional fields of type object.*

## Structure

`OrderInformation42`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillTo` | [`BillTo68`](../../doc/models/bill-to-68.md) | Optional | - |
| `ShipTo` | [`ShipTo31`](../../doc/models/ship-to-31.md) | Optional | - |
| `LineItems` | [`List<LineItem15>`](../../doc/models/line-item-15.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation42 orderInformation42 = new OrderInformation42
{
    BillTo = new BillTo68
    {
        Address1 = "address16",
        Country = "country2",
        Locality = "locality8",
        PostalCode = "postalCode0",
        Email = "email8",
        Address2 = "address20",
        Address3 = "address38",
        Address4 = "address42",
        AdministrativeArea = "administrativeArea4",
        Company = new Company5
        {
            Name = "name0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo31
    {
        Country = "country8",
        FirstName = "firstName0",
        LastName = "lastName8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem15>
    {
        new LineItem15
        {
            UnitPrice = "unitPrice8",
            AllowedExportCountries = new List<string>
            {
                "allowedExportCountries4",
                "allowedExportCountries5",
            },
            RestrictedExportCountries = new List<string>
            {
                "restrictedExportCountries6",
                "restrictedExportCountries7",
            },
            Quantity = 132,
            ProductSku = "productSKU0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem15
        {
            UnitPrice = "unitPrice8",
            AllowedExportCountries = new List<string>
            {
                "allowedExportCountries4",
                "allowedExportCountries5",
            },
            RestrictedExportCountries = new List<string>
            {
                "restrictedExportCountries6",
                "restrictedExportCountries7",
            },
            Quantity = 132,
            ProductSku = "productSKU0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

