
# Self 24

*This model accepts additional fields of type object.*

## Structure

`Self24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the card art asset.<br>example: 'tms/v2/tokens/7020000000010603216/visa/assets/icon' |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Self24 self24 = new Self24
{
    Href = "href2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

