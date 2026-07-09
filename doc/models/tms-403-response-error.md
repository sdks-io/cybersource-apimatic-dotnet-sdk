
# Tms 403 Response Error

*This model accepts additional fields of type object.*

## Structure

`Tms403ResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- forbidden<br>- declined |
| `Message` | `string` | Optional, Read-only | The detailed message related to the type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Tms403ResponseError tms403ResponseError = new Tms403ResponseError
{
    Type = "type6",
    Message = "message4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

