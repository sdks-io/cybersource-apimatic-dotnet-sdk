
# Links 211

*This model accepts additional fields of type object.*

## Structure

`Links211`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Next` | [`List<Next3>`](../../doc/models/next-3.md) | Optional | - |
| `Documentation` | [`List<Documentation>`](../../doc/models/documentation.md) | Optional | - |
| `Self` | [`Self209`](../../doc/models/self-209.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Links211 links211 = new Links211
{
    Next = new List<Next3>
    {
        new Next3
        {
            Href = "href4",
            Title = "title8",
            Method = "method4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Next3
        {
            Href = "href4",
            Title = "title8",
            Method = "method4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Next3
        {
            Href = "href4",
            Title = "title8",
            Method = "method4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Documentation = new List<Documentation>
    {
        new Documentation
        {
            Href = "href4",
            Title = "title8",
            Method = "method6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Documentation
        {
            Href = "href4",
            Title = "title8",
            Method = "method6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Self = new Self209
    {
        Href = "href0",
        Title = "title6",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

