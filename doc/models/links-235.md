
# Links 235

*This model accepts additional fields of type object.*

## Structure

`Links235`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self`](../../doc/models/self.md) | Optional | - |
| `Cancel` | [`Cancel`](../../doc/models/cancel.md) | Optional | - |
| `Suspend` | [`Suspend`](../../doc/models/suspend.md) | Optional | - |
| `Activate` | [`Activate`](../../doc/models/activate.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links235 links235 = new Links235
{
    Self = new Self
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Cancel = new Cancel
    {
        Href = "href4",
        Method = "method4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Suspend = new Suspend
    {
        Href = "href0",
        Method = "method2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Activate = new Activate
    {
        Href = "href4",
        Method = "method4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

