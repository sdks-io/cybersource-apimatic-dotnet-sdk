
# Shipping Address 21

Shipping address used during Follow-On Transaction.

*This model accepts additional fields of type object.*

## Structure

`ShippingAddress21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The Id of the Shipping Address Token.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `ShipTo` | [`ShipTo14`](../../doc/models/ship-to-14.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShippingAddress21 shippingAddress21 = new ShippingAddress21
{
    Id = "id8",
    ShipTo = new ShipTo14
    {
        FirstName = "firstName0",
        LastName = "lastName8",
        Company = "company4",
        Address1 = "address12",
        Address2 = "address26",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

