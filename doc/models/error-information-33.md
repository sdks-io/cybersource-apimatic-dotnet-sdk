
# Error Information 33

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation33`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | 1-word description of why a request succeeded or failed. |
| `Message` | `string` | Optional | The user-facing description for why a request succeeded or failed. |
| `Details` | [`List<Detail>`](../../doc/models/detail.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation33 errorInformation33 = new ErrorInformation33
{
    Reason = "reason8",
    Message = "message2",
    Details = new List<Detail>
    {
        new Detail
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

