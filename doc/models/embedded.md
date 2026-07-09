
# Embedded

Additional resources for the Customer.

*This model accepts additional fields of type object.*

## Structure

`Embedded`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DefaultPaymentInstrument` | [`DefaultPaymentInstrument1`](../../doc/models/default-payment-instrument-1.md) | Optional, Read-only | - |
| `DefaultShippingAddress` | [`DefaultShippingAddress1`](../../doc/models/default-shipping-address-1.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Embedded embedded = new Embedded
{
    DefaultPaymentInstrument = new DefaultPaymentInstrument1
    {
        Links = new Links20
        {
            Self = new Self19
            {
                Href = "href0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Customer = new Customer15
            {
                Href = "href2",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Id = "id4",
        MObject = "object2",
        MDefault = false,
        State = "state0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    DefaultShippingAddress = new DefaultShippingAddress1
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
        Id = "id8",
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
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

