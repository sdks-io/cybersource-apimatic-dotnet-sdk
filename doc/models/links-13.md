
# Links 13

*This model accepts additional fields of type object.*

## Structure

`Links13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self`](../../doc/models/self.md) | Optional | - |
| `UpdateAgreement` | [`UpdateAgreement`](../../doc/models/update-agreement.md) | Optional | - |
| `RevokeAgreement` | [`RevokeAgreement`](../../doc/models/revoke-agreement.md) | Optional | - |
| `Status` | [`Status`](../../doc/models/status.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links13 links13 = new Links13
{
    Self = new Self
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdateAgreement = new UpdateAgreement
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    RevokeAgreement = new RevokeAgreement
    {
        Href = "href8",
        Method = "method0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = new Status
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

