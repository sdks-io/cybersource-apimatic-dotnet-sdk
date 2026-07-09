
# Metadata 2

*This model accepts additional fields of type object.*

## Structure

`Metadata2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardArt` | [`TmsCardArt`](../../doc/models/tms-card-art.md) | Optional, Read-only | Card art associated with the tokenized card. |
| `Issuer` | [`Issuer3`](../../doc/models/issuer-3.md) | Optional, Read-only | Issuer associated with the tokenized card. |
| `Creator` | `string` | Optional, Read-only | The creator of the Tokenized Card. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Metadata2 metadata2 = new Metadata2
{
    CardArt = new TmsCardArt
    {
        ForegroundColor = "foregroundColor8",
        BackgroundColor = "backgroundColor2",
        LabelColor = "labelColor8",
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
    },
    Issuer = new Issuer3
    {
        Name = "name0",
        ShortDescription = "shortDescription6",
        LongDescription = "longDescription0",
        Email = "email6",
        PhoneNumber = "phoneNumber0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Creator = "creator8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

