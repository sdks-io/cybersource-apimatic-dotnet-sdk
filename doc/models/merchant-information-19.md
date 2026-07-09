
# Merchant Information 19

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantDescriptor` | [`MerchantDescriptor34`](../../doc/models/merchant-descriptor-34.md) | Optional | - |
| `MerchantName` | `string` | Optional | Your company’s name as you want it to appear to the customer in the issuing bank’s authentication form.<br>This value overrides the value specified by your merchant bank.<br><br>**Constraints**: *Maximum Length*: `25` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation19 merchantInformation19 = new MerchantInformation19
{
    MerchantDescriptor = new MerchantDescriptor34
    {
        Name = "name2",
        Url = "url6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantName = "merchantName8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

