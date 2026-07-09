
# Embedded 41

Shipping Address Resources.

*This model accepts additional fields of type object.*

## Structure

`Embedded41`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ShippingAddresses` | [`List<ShippingAddress12>`](../../doc/models/shipping-address-12.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Embedded41 embedded41 = new Embedded41
{
    ShippingAddresses = new List<ShippingAddress12>
    {
        new ShippingAddress12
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
            Id = "id4",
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
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

