
# Token Information 1

*This model accepts additional fields of type object.*

## Structure

`TokenInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InstrumentidentifierNew` | `bool?` | Optional | A value of true means the card number or bank account used to create an Instrument Identifier was new and did not already exist in the token vault.<br>A value of false means the card number or bank account used to create an Instrument Identifier already existed in the token vault. |
| `Customer` | [`Customer4`](../../doc/models/customer-4.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument4`](../../doc/models/payment-instrument-4.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress4`](../../doc/models/shipping-address-4.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier3`](../../doc/models/instrument-identifier-3.md) | Optional | - |
| `ThirdPartyToken` | [`ThirdPartyToken1`](../../doc/models/third-party-token-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenInformation1 tokenInformation1 = new TokenInformation1
{
    InstrumentidentifierNew = false,
    Customer = new Customer4
    {
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstrument = new PaymentInstrument4
    {
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShippingAddress = new ShippingAddress4
    {
        Id = "id8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InstrumentIdentifier = new InstrumentIdentifier3
    {
        Id = "id4",
        State = "state0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

