
# Embedded 1

Additional resources for the Payment Instrument.

*This model accepts additional fields of type object.*

## Structure

`Embedded1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InstrumentIdentifier` | [`TmsEmbeddedInstrumentIdentifier`](../../doc/models/tms-embedded-instrument-identifier.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Embedded1 embedded1 = new Embedded1
{
    InstrumentIdentifier = new TmsEmbeddedInstrumentIdentifier
    {
        Links = new Links21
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
        },
        Id = "id4",
        MObject = "object2",
        State = "state0",
        Type = "type6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

