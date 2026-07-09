
# Token Information 4

*This model accepts additional fields of type object.*

## Structure

`TokenInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Jti` | `string` | Optional | TMS Transient Token, 64 hexadecimal id value representing captured payment credentials (including Sensitive Authentication Data, e.g. CVV).<br><br>**Constraints**: *Maximum Length*: `64` |
| `TransientTokenJwt` | `string` | Optional | Flex API Transient Token encoded as JWT (JSON Web Token), e.g. Flex microform or Unified Payment checkout result. |
| `Customer` | [`Customer14`](../../doc/models/customer-14.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress12`](../../doc/models/shipping-address-12.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument11`](../../doc/models/payment-instrument-11.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier12`](../../doc/models/instrument-identifier-12.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenInformation4 tokenInformation4 = new TokenInformation4
{
    Jti = "jti0",
    TransientTokenJwt = "transientTokenJwt8",
    Customer = new Customer14
    {
        Links = new Links19
        {
            Self = new Self18
            {
                Href = "href0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            PaymentInstruments = new PaymentInstruments
            {
                Href = "href0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ShippingAddress = new ShippingAddress11
            {
                Href = "href0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Id = "id0",
        ObjectInformation = new ObjectInformation
        {
            Title = "title0",
            Comment = "comment8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BuyerInformation = new BuyerInformation12
        {
            MerchantCustomerId = "merchantCustomerID6",
            Email = "email6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ClientReferenceInformation = new ClientReferenceInformation42
        {
            Code = "code4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShippingAddress = new ShippingAddress12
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
    PaymentInstrument = new PaymentInstrument11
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
        Id = "id0",
        MObject = "object8",
        MDefault = false,
        State = "state6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

