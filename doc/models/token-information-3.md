
# Token Information 3

*This model accepts additional fields of type object.*

## Structure

`TokenInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ThirdPartyToken` | [`ThirdPartyToken1`](../../doc/models/third-party-token-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenInformation3 tokenInformation3 = new TokenInformation3
{
    ThirdPartyToken = new ThirdPartyToken1
    {
        Source = "source8",
        Id = "id2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

