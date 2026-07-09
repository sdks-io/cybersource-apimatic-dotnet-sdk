
# Tms 500 Response Error

*This model accepts additional fields of type object.*

## Structure

`Tms500ResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- internalError |
| `Message` | `string` | Optional, Read-only | The detailed message related to the type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Tms500ResponseError tms500ResponseError = new Tms500ResponseError
{
    Type = "type6",
    Message = "message4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

