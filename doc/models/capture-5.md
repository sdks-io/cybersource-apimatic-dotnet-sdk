
# Capture 5

This object includes the status of the action and link to the GET method to the following-on capture transaction.

*This model accepts additional fields of type object.*

## Structure

`Capture5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status of the capture if the capture is called. |
| `Links` | [`Links217`](../../doc/models/links-217.md) | Optional | The link to the GET method to the capture transaction if the capture is called. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Capture5 capture5 = new Capture5
{
    Status = "PENDING",
    Links = new Links217
    {
        Self = new Self215
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

