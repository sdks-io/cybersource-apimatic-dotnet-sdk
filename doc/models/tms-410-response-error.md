
# Tms 410 Response Error

*This model accepts additional fields of type object.*

## Structure

`Tms410ResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- notAvailable |
| `Message` | `string` | Optional, Read-only | The detailed message related to the type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Tms410ResponseError tms410ResponseError = new Tms410ResponseError
{
    Type = "type0",
    Message = "message0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

