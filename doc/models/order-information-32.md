
# Order Information 32

*This model accepts additional fields of type object.*

## Structure

`OrderInformation32`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ShipTo` | [`ShipTo13`](../../doc/models/ship-to-13.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation32 orderInformation32 = new OrderInformation32
{
    ShipTo = new ShipTo13
    {
        FirstName = "firstName0",
        LastName = "lastName8",
        Address1 = "address12",
        Address2 = "address26",
        AdministrativeArea = "administrativeArea0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

