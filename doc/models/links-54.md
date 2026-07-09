
# Links 54

*This model accepts additional fields of type object.*

## Structure

`Links54`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Customer` | [`Customer19`](../../doc/models/customer-19.md) | Optional, Read-only | - |
| `PaymentInstruments` | [`PaymentInstruments4`](../../doc/models/payment-instruments-4.md) | Optional, Read-only | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier13`](../../doc/models/instrument-identifier-13.md) | Optional, Read-only | - |
| `TokenizedCard` | [`TokenizedCard12`](../../doc/models/tokenized-card-12.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links54 links54 = new Links54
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
};
```

