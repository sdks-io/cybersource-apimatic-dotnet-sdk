
# Payment Information 2

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountFeatures` | [`AccountFeatures1`](../../doc/models/account-features-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation2 paymentInformation2 = new PaymentInformation2
{
    AccountFeatures = new AccountFeatures1
    {
        Category = "category6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

