
# Links 243

*This model accepts additional fields of type object.*

## Structure

`Links243`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self`](../../doc/models/self.md) | Optional | - |
| `Next` | [`Next4`](../../doc/models/next-4.md) | Optional | - |
| `Prev` | [`Prev3`](../../doc/models/prev-3.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links243 links243 = new Links243
{
    Self = new Self
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Next = new Next4
    {
        Href = "href4",
        Method = "method4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Prev = new Prev3
    {
        Href = "href8",
        Method = "method0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

