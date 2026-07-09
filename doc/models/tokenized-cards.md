
# Tokenized Cards

*This model accepts additional fields of type object.*

## Structure

`TokenizedCards`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Tokenized Card if network token is present. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenizedCards tokenizedCards = new TokenizedCards
{
    Href = "tms/v2/tokenized-cards/352DAB7D2F3A9511E063AF598E0A2FE3",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

