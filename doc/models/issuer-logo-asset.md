
# Issuer Logo Asset

Issuer logo card art asset associated with the tokenized card.

*This model accepts additional fields of type object.*

## Structure

`IssuerLogoAsset`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique identifier for the asset |
| `Links` | [`Links24`](../../doc/models/links-24.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IssuerLogoAsset issuerLogoAsset = new IssuerLogoAsset
{
    Id = "id4",
    Links = new Links24
    {
        Self = new Self23
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

