
# Embedded 12

Payment Instrument Resources.

*This model accepts additional fields of type object.*

## Structure

`Embedded12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentInstruments` | [`List<PaymentInstrument11>`](../../doc/models/payment-instrument-11.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Embedded12 embedded12 = new Embedded12
{
    PaymentInstruments = new List<PaymentInstrument11>
    {
        new PaymentInstrument11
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
            Id = "id8",
            MObject = "object4",
            MDefault = false,
            State = "state6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

