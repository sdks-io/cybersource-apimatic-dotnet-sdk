
# Embedded 55

This object includes either a capture or reversal object. They each has the status of the action and link to the GET method to the following-on capture transaction or reversal transaction.

*This model accepts additional fields of type object.*

## Structure

`Embedded55`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Capture` | [`Capture5`](../../doc/models/capture-5.md) | Optional | This object includes the status of the action and link to the GET method to the following-on capture transaction. |
| `Reversal` | [`Reversal5`](../../doc/models/reversal-5.md) | Optional | This object includes the status of the action and link to the GET method to the following-on reversal transaction. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Embedded55 embedded55 = new Embedded55
{
    Capture = new Capture5
    {
        Status = "status2",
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
    },
    Reversal = new Reversal5
    {
        Status = "status6",
        Links = new Links218
        {
            Self = new Self216
            {
                Href = "href0",
                Method = "method8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

