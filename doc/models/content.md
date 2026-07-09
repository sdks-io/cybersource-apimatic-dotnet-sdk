
# Content

*This model accepts additional fields of type object.*

## Structure

`Content`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | The MIME type of the Asset. |
| `Data` | `string` | Optional | The base64-encoded data of the Asset. |
| `Width` | `int?` | Optional | The width of the Asset in pixels. |
| `Height` | `int?` | Optional | The height of the Asset in pixels. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Content content = new Content
{
    Type = "image/png",
    Data = "iVBORw0KGgoAAAANSUhEUgAA...",
    Width = 1536,
    Height = 969,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

