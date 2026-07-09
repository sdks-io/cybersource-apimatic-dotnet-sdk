
# Post Token Payment Credentials V3 Response

*This model accepts additional fields of type object.*

## Structure

`PostTokenPaymentCredentialsV3Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links54`](../../doc/models/links-54.md) | Optional, Read-only | - |
| `Card` | [`Card28`](../../doc/models/card-28.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard13`](../../doc/models/tokenized-card-13.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PostTokenPaymentCredentialsV3Response postTokenPaymentCredentialsV3Response = new PostTokenPaymentCredentialsV3Response
{
    Links = new Links54
    {
        Customer = new Customer19
        {
            Href = "href2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PaymentInstruments = new PaymentInstruments4
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        InstrumentIdentifier = new InstrumentIdentifier13
        {
            Href = "href6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedCard = new TokenizedCard12
        {
            Href = "href2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Card = new Card28
    {
        Number = "number6",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Type = "type4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard13
    {
        Id = "id0",
        MObject = "object2",
        Source = "source4",
        State = "state4",
        EnrollmentId = "enrollmentId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

