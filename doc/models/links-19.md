
# Links 19

*This model accepts additional fields of type object.*

## Structure

`Links19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self18`](../../doc/models/self-18.md) | Optional, Read-only | - |
| `PaymentInstruments` | [`PaymentInstruments`](../../doc/models/payment-instruments.md) | Optional, Read-only | - |
| `ShippingAddress` | [`ShippingAddress11`](../../doc/models/shipping-address-11.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links19 links19 = new Links19
{
    Self = new Self18
    {
        Href = "href0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstruments = new PaymentInstruments
    {
        Href = "href0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShippingAddress = new ShippingAddress11
    {
        Href = "href0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

