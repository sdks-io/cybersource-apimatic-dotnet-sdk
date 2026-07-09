
# Tokenupdate

*This model accepts additional fields of type object.*

## Structure

`Tokenupdate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status of the token update.<br><br>Possible value is:<br><br>- SUCCESS<br>- SERVER_ERROR<br>- INVALID_REQUEST |
| `Reason` | `string` | Optional | The reason of the status.<br>Possible values:<br><br>- INVALID_DATA<br>- SYSTEM_ERROR<br>- MISSING_FIELD |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Tokenupdate tokenupdate = new Tokenupdate
{
    Status = "status6",
    Reason = "reason2",
    Message = "message8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

