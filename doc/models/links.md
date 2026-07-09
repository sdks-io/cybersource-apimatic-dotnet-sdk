
# Links

*This model accepts additional fields of type object.*

## Structure

`Links`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self`](../../doc/models/self.md) | Optional | - |
| `Reversal` | [`Reversal1`](../../doc/models/reversal-1.md) | Optional | - |
| `Capture` | [`Capture`](../../doc/models/capture.md) | Optional | - |
| `Customer` | [`Customer1`](../../doc/models/customer-1.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument2`](../../doc/models/payment-instrument-2.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress2`](../../doc/models/shipping-address-2.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier1`](../../doc/models/instrument-identifier-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links links = new Links
{
    Self = new Self
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Reversal = new Reversal1
    {
        Href = "href6",
        Method = "method2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Capture = new Capture
    {
        Href = "href2",
        Method = "method6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer1
    {
        Href = "href2",
        Method = "method6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstrument = new PaymentInstrument2
    {
        Href = "href2",
        Method = "method6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

