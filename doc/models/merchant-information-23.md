
# Merchant Information 23

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantDescriptor` | [`MerchantDescriptor38`](../../doc/models/merchant-descriptor-38.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation23 merchantInformation23 = new MerchantInformation23
{
    MerchantDescriptor = new MerchantDescriptor38
    {
        Address1 = "address10",
        AdministrativeArea = "administrativeArea8",
        Contact = "contact0",
        Country = "country6",
        County = "county6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

