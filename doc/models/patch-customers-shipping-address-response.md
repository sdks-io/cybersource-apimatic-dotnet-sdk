
# Patch Customers Shipping Address Response

*This model accepts additional fields of type object.*

## Structure

`PatchCustomersShippingAddressResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links26`](../../doc/models/links-26.md) | Optional, Read-only | - |
| `Id` | `string` | Optional | The Id of the Shipping Address Token.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `Default` | `bool?` | Optional | Flag that indicates whether customer shipping address is the dafault.<br>Possible Values:<br><br>- `true`: Shipping Address is customer's default.<br>- `false`: Shipping Address is not customer's default. |
| `ShipTo` | [`ShipTo14`](../../doc/models/ship-to-14.md) | Optional | - |
| `Metadata` | [`Metadata4`](../../doc/models/metadata-4.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PatchCustomersShippingAddressResponse patchCustomersShippingAddressResponse = new PatchCustomersShippingAddressResponse
{
    Links = new Links26
    {
        Self = new Self25
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Customer = new Customer16
        {
            Href = "href2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Id = "id0",
    MDefault = false,
    ShipTo = new ShipTo14
    {
        FirstName = "firstName0",
        LastName = "lastName8",
        Company = "company4",
        Address1 = "address12",
        Address2 = "address26",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Metadata = new Metadata4
    {
        Creator = "creator4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

