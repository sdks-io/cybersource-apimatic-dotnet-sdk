
# Merchant Descriptor 13

*This model accepts additional fields of type object.*

## Structure

`MerchantDescriptor13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AlternateName` | `string` | Optional | Alternate contact information for your business,such as an email address or URL.<br>This value might be displayed on the cardholder’s statement.<br>When you do not include this value in your capture or credit request, the merchant URL from your CyberSource account is used.<br>Important This value must consist of English characters<br><br>**Constraints**: *Maximum Length*: `13` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDescriptor13 merchantDescriptor13 = new MerchantDescriptor13
{
    AlternateName = "alternateName8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

