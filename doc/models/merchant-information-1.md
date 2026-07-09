
# Merchant Information 1

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantName` | `string` | Optional | Use this field only if you are requesting payment with Payer Authentication serice together.<br><br>Your company’s name as you want it to appear to the customer in the issuing bank’s authentication form.<br>This value overrides the value specified by your merchant bank.<br><br>**Constraints**: *Maximum Length*: `25` |
| `MerchantDescriptor` | [`MerchantDescriptor1`](../../doc/models/merchant-descriptor-1.md) | Optional | - |
| `CategoryCode` | `string` | Optional | The value for this field is a four-digit number that the payment card industry uses to classify<br>merchants into market segments. A payment card company assigned one or more of these values to your business when you started<br>accepting the payment card company's cards. When you do not include this field in your request, Cybersource uses the value in your<br>Cybersource account. Use this field only for clearing with your acquirer.<br><br>**Constraints**: *Maximum Length*: `4` |
| `ReturnUrl` | `string` | Optional | URL for displaying payment results to the consumer (notifications) after the transaction is processed. Usually this URL belongs to merchant and its behavior is defined by merchant<br><br>**Constraints**: *Minimum Length*: `7`, *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation1 merchantInformation1 = new MerchantInformation1
{
    MerchantName = "merchantName4",
    MerchantDescriptor = new MerchantDescriptor1
    {
        StoreId = "storeId6",
        StoreName = "storeName4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CategoryCode = "categoryCode4",
    ReturnUrl = "returnUrl8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

