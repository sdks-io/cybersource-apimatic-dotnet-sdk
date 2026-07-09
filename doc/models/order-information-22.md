
# Order Information 22

*This model accepts additional fields of type object.*

## Structure

`OrderInformation22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillTo` | [`BillTo9`](../../doc/models/bill-to-9.md) | Optional | - |
| `ShipTo` | [`ShipTo7`](../../doc/models/ship-to-7.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation22 orderInformation22 = new OrderInformation22
{
    BillTo = new BillTo9
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        Address1 = "address16",
        Address2 = "address20",
        Locality = "locality8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo7
    {
        FirstName = "firstName0",
        LastName = "lastName8",
        Address1 = "address12",
        Address2 = "address26",
        Locality = "locality4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

