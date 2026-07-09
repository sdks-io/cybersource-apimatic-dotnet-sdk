
# Tms Merchant Information 2

*This model accepts additional fields of type object.*

## Structure

`TmsMerchantInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantDescriptor` | [`MerchantDescriptor15`](../../doc/models/merchant-descriptor-15.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TmsMerchantInformation2 tmsMerchantInformation2 = new TmsMerchantInformation2
{
    MerchantDescriptor = new MerchantDescriptor15
    {
        Name = "name2",
        Url = "url6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

