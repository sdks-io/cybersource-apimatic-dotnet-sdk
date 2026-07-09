
# Links 218

The link to the GET method to the reversal transaction if the auth reversal is called.

*This model accepts additional fields of type object.*

## Structure

`Links218`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self216`](../../doc/models/self-216.md) | Optional | The object holds http method and endpoint if the reversal is called. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links218 links218 = new Links218
{
    Self = new Self216
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

