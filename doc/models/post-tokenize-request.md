
# Post Tokenize Request

*This model accepts additional fields of type object.*

## Structure

`PostTokenizeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProcessingInformation` | [`ProcessingInformation28`](../../doc/models/processing-information-28.md) | Optional | - |
| `TokenInformation` | [`TokenInformation4`](../../doc/models/token-information-4.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

PostTokenizeRequest postTokenizeRequest = new PostTokenizeRequest
{
    ProcessingInformation = new ProcessingInformation28
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ActionTokenTypes = new List<string>
        {
            "actionTokenTypes2",
            "actionTokenTypes3",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenInformation = new TokenInformation4
    {
        Jti = "jti6",
        TransientTokenJwt = "transientTokenJwt4",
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
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

