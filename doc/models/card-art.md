
# Card Art

*This model accepts additional fields of type object.*

## Structure

`CardArt`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CombinedAsset` | [`CombinedAsset6`](../../doc/models/combined-asset-6.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CardArt cardArt = new CardArt
{
    CombinedAsset = new CombinedAsset6
    {
        Update = "update6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

