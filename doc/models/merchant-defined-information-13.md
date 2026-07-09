
# Merchant Defined Information 13

Contains merchant-defined key-value pairs.

*This model accepts additional fields of type object.*

## Structure

`MerchantDefinedInformation13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Key` | `string` | Optional | Fields that you can use to store information. The value<br>appears in the Case Management Details window in the<br>Business Center. The first four fields are the same fields<br>that are used by the Secure Data services. See request<br>code examples.<br>**Warning** Merchant-defined data fields are not intended<br>to and must not be used to capture personally identifying<br>information. Accordingly, merchants are prohibited from<br>capturing, obtaining, and/or transmitting any personally<br>identifying information in or via the merchant-defined data<br>fields. Personally identifying information includes, but is<br>not limited to, address, credit card number, social security<br>number, driver's license number, state-issued<br>identification number, passport number, and card<br>verification numbers (CVV, CVC2, CVV2, CID, CVN). In<br>the event CyberSource discovers that a merchant is<br>capturing and/or transmitting personally identifying<br>information via the merchant-defined data fields, whether<br>or not intentionally, CyberSource will immediately<br>suspend the merchant's account, which will result in a<br>rejection of any and all transaction requests submitted by<br>the merchant after the point of suspension.<br><br>**Constraints**: *Maximum Length*: `255` |
| `MValue` | `string` | Optional | String value for the key<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDefinedInformation13 merchantDefinedInformation13 = new MerchantDefinedInformation13
{
    Key = "key2",
    MValue = "value4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

