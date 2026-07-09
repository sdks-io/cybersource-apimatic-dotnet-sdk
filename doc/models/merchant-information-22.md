
# Merchant Information 22

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantDescriptor` | [`MerchantDescriptor37`](../../doc/models/merchant-descriptor-37.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation22 merchantInformation22 = new MerchantInformation22
{
    MerchantDescriptor = new MerchantDescriptor37
    {
        Name = "name2",
        Locality = "locality2",
        Country = "country6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

