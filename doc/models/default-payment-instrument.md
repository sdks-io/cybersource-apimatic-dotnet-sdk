
# Default Payment Instrument

*This model accepts additional fields of type object.*

## Structure

`DefaultPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The Id of the Customers default Payment Instrument |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DefaultPaymentInstrument defaultPaymentInstrument = new DefaultPaymentInstrument
{
    Id = "id4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

