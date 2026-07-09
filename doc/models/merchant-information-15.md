
# Merchant Information 15

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantDescriptor` | [`MerchantDescriptor`](../../doc/models/merchant-descriptor.md) | Optional | - |
| `CancelUrl` | `string` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `SuccessUrl` | `string` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `2048` |
| `FailureUrl` | `string` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `NoteToBuyer` | `string` | Optional | Free-form text field.<br><br>**Constraints**: *Maximum Length*: `25` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation15 merchantInformation15 = new MerchantInformation15
{
    MerchantDescriptor = new MerchantDescriptor
    {
        Name = "name2",
        AlternateName = "alternateName0",
        Contact = "contact0",
        Address1 = "address10",
        Locality = "locality2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CancelUrl = "cancelUrl8",
    SuccessUrl = "successUrl6",
    FailureUrl = "failureUrl4",
    NoteToBuyer = "noteToBuyer2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

