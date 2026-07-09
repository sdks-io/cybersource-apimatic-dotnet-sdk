
# Merchant Information 7

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoryCode` | `string` | Optional | The value for this field is a four-digit number that the payment card industry uses to classify<br>merchants into market segments. A payment card company assigned one or more of these values to your business when you started<br>accepting the payment card company's cards. When you do not include this field in your request, Cybersource uses the value in your<br>Cybersource account. Use this field only for clearing with your acquirer.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation7 merchantInformation7 = new MerchantInformation7
{
    CategoryCode = "categoryCode0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

