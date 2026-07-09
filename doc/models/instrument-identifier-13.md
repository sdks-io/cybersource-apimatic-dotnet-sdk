
# Instrument Identifier 13

*This model accepts additional fields of type object.*

## Structure

`InstrumentIdentifier13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Instrument Identifier. Present when requesting payment credentials for a TMS Instrument Identifier token. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InstrumentIdentifier13 instrumentIdentifier13 = new InstrumentIdentifier13
{
    Href = "/tms/v1/instrumentidentifiers/47CA82673608D3EAE063AF598E0A5792",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

