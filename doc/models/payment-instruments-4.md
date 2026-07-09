
# Payment Instruments 4

*This model accepts additional fields of type object.*

## Structure

`PaymentInstruments4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Payment Instrument. Present when requesting payment credentials for a TMS Customer Payment Instrument token. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInstruments4 paymentInstruments4 = new PaymentInstruments4
{
    Href = "/tms/v2/customers/47CA82673612D3EAE063AF598E0A5792/payment-instruments/47CA82673619D3EAE063AF598E0A5792",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

