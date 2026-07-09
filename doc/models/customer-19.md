
# Customer 19

*This model accepts additional fields of type object.*

## Structure

`Customer19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Customer. Present when requesting payment credentials for a TMS customer token. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Customer19 customer19 = new Customer19
{
    Href = "/tms/v2/customers/47CA82673612D3EAE063AF598E0A5792",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

