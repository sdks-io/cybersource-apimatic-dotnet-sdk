
# Error Information 8

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | - |
| `Message` | `string` | Optional | - |
| `Details` | [`List<Detail31>`](../../doc/models/detail-31.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation8 errorInformation8 = new ErrorInformation8
{
    Reason = "reason4",
    Message = "message8",
    Details = new List<Detail31>
    {
        new Detail31
        {
            Field = "field4",
            Message = "message0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

