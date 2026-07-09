
# Tms 404 Response Error

*This model accepts additional fields of type object.*

## Structure

`Tms404ResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- notFound<br>- subscriptionNotFound |
| `Message` | `string` | Optional, Read-only | The detailed message related to the type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Tms404ResponseError tms404ResponseError = new Tms404ResponseError
{
    Type = "type0",
    Message = "message0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

