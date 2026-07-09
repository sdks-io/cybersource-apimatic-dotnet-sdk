
# Tokencreate

*This model accepts additional fields of type object.*

## Structure

`Tokencreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status of the token create.<br><br>Possible value is:<br><br>- SUCCESS<br>- SERVER_ERROR<br>- INVALID_REQUEST |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- INVALID_DATA<br>- SYSTEM_ERROR<br>- MISSING_FIELD |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Tokencreate tokencreate = new Tokencreate
{
    Status = "status2",
    Reason = "reason8",
    Message = "message6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

