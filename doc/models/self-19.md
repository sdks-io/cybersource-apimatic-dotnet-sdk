
# Self 19

*This model accepts additional fields of type object.*

## Structure

`Self19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Payment Instrument. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Self19 self19 = new Self19
{
    Href = "/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3/payment-instruments",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

