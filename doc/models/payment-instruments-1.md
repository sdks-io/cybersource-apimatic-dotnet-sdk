
# Payment Instruments 1

*This model accepts additional fields of type object.*

## Structure

`PaymentInstruments1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Instrument Identifiers Payment Instruments. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInstruments1 paymentInstruments1 = new PaymentInstruments1
{
    Href = "tms/v1/instrumentidentifiers/7010000000016241111/paymentinstruments",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

