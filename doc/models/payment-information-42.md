
# Payment Information 42

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation42`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card129`](../../doc/models/card-129.md) | Optional | - |
| `Customer` | [`Customer60`](../../doc/models/customer-60.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier`](../../doc/models/instrument-identifier.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation42 paymentInformation42 = new PaymentInformation42
{
    Card = new Card129
    {
        Number = "number6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer60
    {
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstrument = new PaymentInstrument
    {
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InstrumentIdentifier = new InstrumentIdentifier
    {
        Id = "id4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

