
# Tms Merchant Information

*This model accepts additional fields of type object.*

## Structure

`TmsMerchantInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantDescriptor` | [`MerchantDescriptor13`](../../doc/models/merchant-descriptor-13.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TmsMerchantInformation tmsMerchantInformation = new TmsMerchantInformation
{
    MerchantDescriptor = new MerchantDescriptor13
    {
        AlternateName = "alternateName0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

