
# Error Information 5

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason of the status. |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `Details` | [`List<Detail18>`](../../doc/models/detail-18.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation5 errorInformation5 = new ErrorInformation5
{
    Reason = "reason0",
    Message = "message6",
    Details = new List<Detail18>
    {
        new Detail18
        {
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

