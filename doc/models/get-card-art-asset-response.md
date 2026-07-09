
# Get Card Art Asset Response

Represents the Card Art Asset associated to the Network Token.

*This model accepts additional fields of type object.*

## Structure

`GetCardArtAssetResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique identifier for the Card Art Asset. |
| `Type` | `string` | Optional | The type of Card Art Asset. |
| `Provider` | `string` | Optional | The provider of the Card Art Asset. |
| `Content` | [`List<Content>`](../../doc/models/content.md) | Optional | Array of content objects representing the Card Art Asset. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

GetCardArtAssetResponse getCardArtAssetResponse = new GetCardArtAssetResponse
{
    Id = "84cfb836a0000859be62c766bdc9e510",
    Type = "cardArtCombined",
    Provider = "vts",
    Content = new List<Content>
    {
        new Content
        {
            Type = "type6",
            Data = "data4",
            Width = 248,
            Height = 156,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Content
        {
            Type = "type6",
            Data = "data4",
            Width = 248,
            Height = 156,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

