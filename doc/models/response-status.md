
# Response Status

*This model accepts additional fields of type object.*

## Structure

`ResponseStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `double?` | Optional | HTTP Status code. |
| `Reason` | `string` | Optional | Error Reason Code. |
| `Message` | `string` | Optional | Error Message. |
| `CorrelationId` | `string` | Optional | API correlation ID. |
| `Details` | [`List<Detail73>`](../../doc/models/detail-73.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ResponseStatus responseStatus = new ResponseStatus
{
    Status = 26.76,
    Reason = "reason0",
    Message = "message4",
    CorrelationId = "correlationId4",
    Details = new List<Detail73>
    {
        new Detail73
        {
            Location = "location4",
            Message = "message0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Detail73
        {
            Location = "location4",
            Message = "message0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

