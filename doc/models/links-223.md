
# Links 223

*This model accepts additional fields of type object.*

## Structure

`Links223`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self221`](../../doc/models/self-221.md) | Optional | A GET link to the AFT |
| `Reversal` | [`Reversal6`](../../doc/models/reversal-6.md) | Optional | A POST link for a reversal |
| `Refund` | [`Refund1`](../../doc/models/refund-1.md) | Optional | A POST link for a refund |
| `Customer` | [`Customer58`](../../doc/models/customer-58.md) | Optional | A GET link to the customer supplied in the AFT |
| `PaymentInstrument` | [`PaymentInstrument24`](../../doc/models/payment-instrument-24.md) | Optional | A GET link to the payment instrument supplied in the AFT |
| `InstrumentIdentifier` | [`InstrumentIdentifier35`](../../doc/models/instrument-identifier-35.md) | Optional | A GET link to the instrument identifier used in the AFT |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links223 links223 = new Links223
{
    Self = new Self221
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Reversal = new Reversal6
    {
        Href = "href6",
        Method = "method2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Refund = new Refund1
    {
        Href = "href0",
        Method = "method2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer58
    {
        Href = "href2",
        Method = "method6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstrument = new PaymentInstrument24
    {
        Href = "href2",
        Method = "method6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

