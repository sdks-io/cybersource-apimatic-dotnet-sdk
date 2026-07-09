
# Tokenized Card 12

*This model accepts additional fields of type object.*

## Structure

`TokenizedCard12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Tokenized Card. Present when a network token is available. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenizedCard12 tokenizedCard12 = new TokenizedCard12
{
    Href = "/tms/v2/tokenized-cards/47CA8267360FD3EAE063AF598E0A5792",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

