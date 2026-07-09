
# Token Information 11

*This model accepts additional fields of type object.*

## Structure

`TokenInformation11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Customer` | [`Customer4`](../../doc/models/customer-4.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument4`](../../doc/models/payment-instrument-4.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress4`](../../doc/models/shipping-address-4.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier37`](../../doc/models/instrument-identifier-37.md) | Optional | - |
| `Jti` | `string` | Optional | TMS Transient Token, 64 hexadecimal id value representing captured payment credentials (including Sensitive Authentication Data, e.g. CVV). |
| `TransientTokenJwt` | `string` | Optional | Flex API Transient Token encoded as JWT (JSON Web Token), e.g. Flex microform or Unified Payment checkout result. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenInformation11 tokenInformation11 = new TokenInformation11
{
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
    InstrumentIdentifier = new InstrumentIdentifier37
    {
        Id = "id4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Jti = "jti2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

