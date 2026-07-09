
# Order Information 19

*This model accepts additional fields of type object.*

## Structure

`OrderInformation19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillTo` | [`BillTo6`](../../doc/models/bill-to-6.md) | Optional | - |
| `ShipTo` | [`ShipTo6`](../../doc/models/ship-to-6.md) | Optional | - |
| `AmountDetails` | [`AmountDetails22`](../../doc/models/amount-details-22.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation19 orderInformation19 = new OrderInformation19
{
    BillTo = new BillTo6
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        NameSuffix = "nameSuffix8",
        Address1 = "address16",
        Address2 = "address20",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo6
    {
        FirstName = "firstName0",
        LastName = "lastName8",
        Address1 = "address12",
        Address2 = "address26",
        Locality = "locality4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmountDetails = new AmountDetails22
    {
        RefundBalance = "refundBalance2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

