
# Tms Card Art

Card art associated with the tokenized card.

*This model accepts additional fields of type object.*

## Structure

`TmsCardArt`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ForegroundColor` | `string` | Optional, Read-only | Card foreground color. |
| `BackgroundColor` | `string` | Optional, Read-only | Card background color. |
| `LabelColor` | `string` | Optional, Read-only | Card label color. |
| `CombinedAsset` | [`CombinedAsset`](../../doc/models/combined-asset.md) | Optional, Read-only | Combined card art asset associated with the tokenized card. |
| `BrandLogoAsset` | [`BrandLogoAsset`](../../doc/models/brand-logo-asset.md) | Optional, Read-only | Brand logo card art asset associated with the tokenized card. |
| `IssuerLogoAsset` | [`IssuerLogoAsset`](../../doc/models/issuer-logo-asset.md) | Optional, Read-only | Issuer logo card art asset associated with the tokenized card. |
| `IconAsset` | [`IconAsset`](../../doc/models/icon-asset.md) | Optional, Read-only | Icon card art asset associated with the tokenized card. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TmsCardArt tmsCardArt = new TmsCardArt
{
    ForegroundColor = "foregroundColor4",
    BackgroundColor = "backgroundColor0",
    LabelColor = "labelColor0",
    CombinedAsset = new CombinedAsset
    {
        Id = "id2",
        Links = new Links22
        {
            Self = new Self21
            {
                Href = "href0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BrandLogoAsset = new BrandLogoAsset
    {
        Id = "id6",
        Links = new Links23
        {
            Self = new Self22
            {
                Href = "href0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

