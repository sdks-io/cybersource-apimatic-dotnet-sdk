
# Point of Sale Information 2

*This model accepts additional fields of type object.*

## Structure

`PointOfSaleInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Emv` | [`Emv2`](../../doc/models/emv-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PointOfSaleInformation2 pointOfSaleInformation2 = new PointOfSaleInformation2
{
    Emv = new Emv2
    {
        Tags = "tags4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

