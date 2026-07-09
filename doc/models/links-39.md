
# Links 39

*This model accepts additional fields of type object.*

## Structure

`Links39`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self38`](../../doc/models/self-38.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links39 links39 = new Links39
{
    Self = new Self38
    {
        Href = "href0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

