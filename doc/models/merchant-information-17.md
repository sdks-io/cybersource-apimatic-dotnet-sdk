
# Merchant Information 17

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantDescriptor` | [`MerchantDescriptor11`](../../doc/models/merchant-descriptor-11.md) | Optional | - |
| `CancelUrl` | `string` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `SuccessUrl` | `string` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `2048` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation17 merchantInformation17 = new MerchantInformation17
{
    MerchantDescriptor = new MerchantDescriptor11
    {
        Name = "name2",
        Email = "email4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CancelUrl = "cancelUrl2",
    SuccessUrl = "successUrl2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

