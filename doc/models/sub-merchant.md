
# Sub Merchant

*This model accepts additional fields of type object.*

## Structure

`SubMerchant`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardAcceptorId` | `string` | Optional | Unique identifier assigned by the payment card company to the sub-merchant.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Id` | `string` | Optional | The ID you assigned to your sub-merchant.<br>CyberSource through VisaNet: For American Express transaction, the value for this field corresponds to the following data in the TC 33 capture file:<br><br>- Record: CP01 TCRB<br>- Position: 65-84<br>- Field: American Express Seller ID<br>  For  Mastercard transactions, the value for this field corresponds to the following data in the TC 33 capture file:<br>- Record: CP01 TCR6<br>- Position: 117-131<br>- Field: Sub-Merchant ID<br>  FDC Compass: This value must consist of uppercase characters.<br><br>American Express Direct: String (20)<br>CyberSource through VisaNet with American Express: String (20)<br>CyberSource through VisaNet with Visa,Mastercard and Discover: String (15)<br>FDC Compass: String (20)<br>FDC Nashville Global: String (14)<br><br>**Constraints**: *Maximum Length*: `20` |
| `Name` | `string` | Optional | Sub-merchant’s business name.<br><br>#### American Express Direct<br><br>The maximum length of the sub-merchant name depends on the length of the aggregator name. The combined length for both values must not exceed 36 characters.<br><br>#### CyberSource through VisaNet<br><br>With American Express, the maximum length of the sub-merchant name depends on the length of the aggregator name. The combined length for both values must not exceed 36 characters. The value for this field does not map to the TC 33 capture file5.<br><br>#### FDC Compass<br><br>This value must consist of uppercase characters.<br><br>#### FDC Nashville Global<br><br>With Mastercard, the maximum length of the sub-merchant name depends on the length of the aggregator name:<br><br>- If aggregator name length is 1 through 3, maximum sub-merchant name length is 21.<br>- If aggregator name length is 4 through 7, maximum sub-merchant name length is 17.<br>- If aggregator name length is 8 through 12, maximum sub-merchant name length is 12.<br><br>**Constraints**: *Maximum Length*: `37` |
| `Address1` | `string` | Optional | First line of the sub-merchant’s street address.<br><br>#### CyberSource through VisaNet<br><br>The value for this field does not map to the TC 33 capture file5.<br><br>#### FDC Compass<br><br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `38` |
| `Locality` | `string` | Optional | Sub-merchant’s city.<br><br>#### CyberSource through VisaNet<br><br>The value for this field does not map to the TC 33 capture file5.<br><br>#### FDC Compass<br><br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `21` |
| `AdministrativeArea` | `string` | Optional | Sub-merchant’s state or province.<br><br>#### CyberSource through VisaNet<br><br>The value for this field does not map to the TC 33 capture file5.<br><br>#### FDC Compass<br><br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Region` | `string` | Optional | Sub-merchant’s region.<br><br>**Example**\<br>`NE` indicates that the sub-merchant is in the northeast region.<br><br>**Constraints**: *Maximum Length*: `3` |
| `PostalCode` | `string` | Optional | Partial postal code for the sub-merchant’s address.<br><br>#### CyberSource through VisaNet<br><br>The value for this field does not map to the TC 33 capture file5.<br><br>#### FDC Compass<br><br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Country` | `string` | Optional | Sub-merchant’s country. Use the [ISO Standard Country Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf).<br><br>#### CyberSource through VisaNet<br><br>The value for this field does not map to the TC 33 capture file.<br><br>#### FDC Compass<br><br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `3` |
| `Email` | `string` | Optional | Sub-merchant’s email address.<br><br>**Maximum length for processors**<br><br>- American Express Direct: 40<br>- CyberSource through VisaNet: 40<br>- FDC Compass: 40<br>- FDC Nashville Global: 19<br><br>#### CyberSource through VisaNet<br><br>With American Express, the value for this field corresponds to the following data in the TC 33 capture file:<br><br>- Record: CP01 TCRB<br>- Position: 25-64<br>- Field: American Express Seller E-mail Address<br><br>**Note** The TC 33 Capture file contains information about the purchases and refunds that a merchant submits to CyberSource. CyberSource through VisaNet creates the TC 33 Capture file at the end of the day and sends it to the merchant’s acquirer, who uses this information to facilitate end-of-day clearing processing with payment card companies.<br><br>**Constraints**: *Maximum Length*: `40` |
| `PhoneNumber` | `string` | Optional | Sub-merchant’s telephone number.<br><br>**Maximum length for procesors**<br><br>- American Express Direct: 20<br>- CyberSource through VisaNet: 20<br>- FDC Compass: 13<br>- FDC Nashville Global: 10<br><br>#### CyberSource through VisaNet<br><br>With American Express, the value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCRB<br>- Position: 5-24<br>- Field: American Express Seller Telephone Number<br><br>**FDC Compass**\<br>This value must consist of uppercase characters. Use one of these recommended formats:\<br>`NNN-NNN-NNNN`\<br>`NNN-AAAAAAA`<br><br>**Constraints**: *Maximum Length*: `20` |
| `MerchantCategoryCode` | `double?` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubMerchant subMerchant = new SubMerchant
{
    CardAcceptorId = "cardAcceptorId0",
    Id = "id6",
    Name = "name6",
    Address1 = "address16",
    Locality = "locality4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

