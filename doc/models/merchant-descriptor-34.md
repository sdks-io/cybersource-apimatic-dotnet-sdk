
# Merchant Descriptor 34

*This model accepts additional fields of type object.*

## Structure

`MerchantDescriptor34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Your merchant name.<br><br>**Note** For Paymentech processor using Cybersource Payouts, the maximum data length is 22.<br><br>#### PIN debit<br><br>Your business name. This name is displayed on the cardholder’s statement. When you<br>include more than one consecutive space, extra spaces are removed.<br><br>When you do not include this value in your PIN debit request, the merchant name from your account is used.<br>**Important** This value must consist of English characters.<br><br>Optional field for PIN debit credit or PIN debit purchase requests.<br><br>#### Airline processing<br><br>Your merchant name. This name is displayed on the cardholder’s statement. When you include more than one consecutive space, extra spaces are removed.<br><br>**Note** Some airline fee programs may require the original ticket number (ticket identifier) or the ancillary service description in positions 13 through 23 of this field.<br><br>**Important** This value must consist of English characters.<br><br>Required for captures and credits. |
| `Url` | `string` | Optional | Address of company's website provided by merchant<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDescriptor34 merchantDescriptor34 = new MerchantDescriptor34
{
    Name = "name8",
    Url = "url2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

