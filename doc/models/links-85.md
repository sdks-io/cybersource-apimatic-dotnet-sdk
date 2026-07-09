
# Links 85

*This model accepts additional fields of type object.*

## Structure

`Links85`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self83`](../../doc/models/self-83.md) | Optional, Read-only | - |
| `First` | [`First`](../../doc/models/first.md) | Optional, Read-only | - |
| `Prev` | [`Prev`](../../doc/models/prev.md) | Optional, Read-only | - |
| `Next` | [`Next`](../../doc/models/next.md) | Optional, Read-only | - |
| `Last` | [`Last`](../../doc/models/last.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links85 links85 = new Links85
{
    Self = new Self83
    {
        Href = "href0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    First = new First
    {
        Href = "href2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Prev = new Prev
    {
        Href = "href8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Next = new Next
    {
        Href = "href4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Last = new Last
    {
        Href = "href2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

