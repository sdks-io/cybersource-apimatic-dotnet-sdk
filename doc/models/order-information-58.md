
# Order Information 58

*This model accepts additional fields of type object.*

## Structure

`OrderInformation58`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillTo` | [`BillTo74`](../../doc/models/bill-to-74.md) | Optional | - |
| `ShipTo` | [`ShipTo34`](../../doc/models/ship-to-34.md) | Optional | - |
| `AmountDetails` | [`AmountDetails5`](../../doc/models/amount-details-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation58 orderInformation58 = new OrderInformation58
{
    BillTo = new BillTo74
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        Address1 = "address16",
        Email = "email8",
        Country = "country2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo34
    {
        FirstName = "firstName0",
        LastName = "lastName8",
        Address1 = "address12",
        Country = "country8",
        PhoneNumber = "phoneNumber4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmountDetails = new AmountDetails5
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

