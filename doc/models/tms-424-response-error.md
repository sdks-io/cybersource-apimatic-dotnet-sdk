
# Tms 424 Response Error

*This model accepts additional fields of type object.*

## Structure

`Tms424ResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- notFound |
| `Message` | `string` | Optional, Read-only | The detailed message related to the type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Tms424ResponseError tms424ResponseError = new Tms424ResponseError
{
    Type = "type6",
    Message = "message6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

