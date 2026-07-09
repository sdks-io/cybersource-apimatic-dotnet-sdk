
# Tms Point of Sale Information

*This model accepts additional fields of type object.*

## Structure

`TmsPointOfSaleInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EmvTags` | [`List<EmvTag>`](../../doc/models/emv-tag.md) | Required | **Constraints**: *Minimum Items*: `1`, *Maximum Items*: `50` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

TmsPointOfSaleInformation tmsPointOfSaleInformation = new TmsPointOfSaleInformation
{
    EmvTags = new List<EmvTag>
    {
        new EmvTag
        {
            Tag = "5A",
            MValue = "4111111111111111",
            Source = "CARD",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

