
# Error Information 12

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason of status |
| `Message` | `string` | Optional | The detailed message related to the status and reason listed above. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ErrorInformation12 errorInformation12 = new ErrorInformation12
{
    Reason = "reason2",
    Message = "message6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

