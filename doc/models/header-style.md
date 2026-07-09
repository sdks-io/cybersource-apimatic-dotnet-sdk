
# Header Style

*This model accepts additional fields of type object.*

## Structure

`HeaderStyle`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FontColor` | `string` | Optional | The invoice font color. The format is a valid hexadecimal code prefixed with `#`, such as `#000000` for black.<br><br>**Constraints**: *Maximum Length*: `7`, *Pattern*: `^#(?:[0-9a-fA-F]{3}){1,2}$` |
| `BackgroundColor` | `string` | Optional | The invoice background color. The format is a valid hexadecimal code prefixed with `#`, such as `#ffffff` for white.<br><br>**Constraints**: *Maximum Length*: `7`, *Pattern*: `^#(?:[0-9a-fA-F]{3}){1,2}$` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

HeaderStyle headerStyle = new HeaderStyle
{
    FontColor = "fontColor6",
    BackgroundColor = "backgroundColor4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

