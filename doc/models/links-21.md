
# Links 21

*This model accepts additional fields of type object.*

## Structure

`Links21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self20`](../../doc/models/self-20.md) | Optional, Read-only | - |
| `PaymentInstruments` | [`PaymentInstruments1`](../../doc/models/payment-instruments-1.md) | Optional, Read-only | - |
| `TokenizedCards` | [`TokenizedCards`](../../doc/models/tokenized-cards.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links21 links21 = new Links21
{
    Self = new Self20
    {
        Href = "href0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstruments = new PaymentInstruments1
    {
        Href = "href0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCards = new TokenizedCards
    {
        Href = "href0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

