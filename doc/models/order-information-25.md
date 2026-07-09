
# Order Information 25

*This model accepts additional fields of type object.*

## Structure

`OrderInformation25`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillTo` | [`BillTo11`](../../doc/models/bill-to-11.md) | Optional | - |
| `ShipTo` | [`ShipTo8`](../../doc/models/ship-to-8.md) | Optional | - |
| `AmountDetails` | [`AmountDetails27`](../../doc/models/amount-details-27.md) | Optional | - |
| `ShippingDetails` | [`ShippingDetails5`](../../doc/models/shipping-details-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation25 orderInformation25 = new OrderInformation25
{
    BillTo = new BillTo11
    {
        Title = "title4",
        FirstName = "firstName4",
        MiddleName = "middleName6",
        LastName = "lastName2",
        NameSuffix = "nameSuffix8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo8
    {
        Method = "method8",
        FirstName = "firstName0",
        LastName = "lastName8",
        Address1 = "address12",
        Address2 = "address26",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmountDetails = new AmountDetails27
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShippingDetails = new ShippingDetails5
    {
        ShippingMethod = "shippingMethod6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

