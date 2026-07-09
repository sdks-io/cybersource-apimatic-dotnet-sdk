
# Merchant Descriptor

*This model accepts additional fields of type object.*

## Structure

`MerchantDescriptor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Your merchant name.<br><br>**Note** For Paymentech processor using Cybersource Payouts, the maximum data length is 22.<br><br>#### PIN debit<br><br>Your business name. This name is displayed on the cardholder’s statement. When you<br>include more than one consecutive space, extra spaces are removed.<br><br>When you do not include this value in your PIN debit request, the merchant name from your account is used.<br>**Important** This value must consist of English characters.<br><br>Optional field for PIN debit credit or PIN debit purchase requests.<br><br>#### Airline processing<br><br>Your merchant name. This name is displayed on the cardholder’s statement. When you include more than one consecutive space, extra spaces are removed.<br><br>**Note** Some airline fee programs may require the original ticket number (ticket identifier) or the ancillary service description in positions 13 through 23 of this field.<br><br>**Important** This value must consist of English characters.<br><br>Required for captures and credits. |
| `AlternateName` | `string` | Optional | An alternate name for the merchant.<br><br>**Constraints**: *Maximum Length*: `13` |
| `Contact` | `string` | Optional | Contact information for the merchant.<br><br>**Note** These are the maximum data lengths for the following payment processors:<br><br>- FDCCompass (13)<br>- Paymentech (13)<br><br>**Constraints**: *Maximum Length*: `25` |
| `Address1` | `string` | Optional | First line of merchant's address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Locality` | `string` | Optional | Merchant's City.<br><br>#### PIN debit<br><br>City for your business location. This value might be displayed on the cardholder’s statement.<br><br>When you do not include this value in your PIN debit request, the merchant name from your account is used.<br>**Important** This value must consist of English characters.<br><br>Optional field for PIN debit credit or PIN debit purchase requests.<br><br>**Constraints**: *Maximum Length*: `30` |
| `Country` | `string` | Optional | Merchant's country.<br><br>#### PIN debit<br><br>Country code for your business location. Use the [ISO Standard Country Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf)<br>This value might be displayed on the cardholder’s statement.<br><br>When you do not include this value in your PIN debit request, the merchant name from your account is used.<br>**Important** This value must consist of English characters.<br>**Note** If your business is located in the U.S. or Canada and you include this field in a<br>request, you must also include `merchantInformation.merchantDescriptor.administrativeArea`.<br><br>Optional field for PIN debit credit or PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `3` |
| `PostalCode` | `string` | Optional | Merchant's postal code.<br><br>#### PIN debit<br><br>Postal code for your business location. This value might be displayed on the cardholder’s statement.<br><br>If your business is domiciled in the U.S., you can use a 5-digit or 9-digit postal code. A 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br>Example: `12345-6789`<br><br>If your business is domiciled in Canada, you can use a 6-digit or 9-digit postal code. A 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space]<br>[numeric][alpha][numeric]<br>Example: `A1B 2C3`<br><br>When you do not include this value in your PIN debit request, the merchant name from your account is used.<br>**Important** This value must consist of English characters.<br><br>**Note** This field is supported only for businesses located in the U.S. or Canada.<br>**Important** Mastercard requires a postal code for any country that uses postal codes.<br>You can provide the postal code in your account or you can include this field in your request.<br><br>Optional field for PIN debit credit or PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `14` |
| `AdministrativeArea` | `string` | Optional | The state where the merchant is located.<br><br>#### PIN debit<br><br>State code or region code for your business. Use the Use the [State, Province, and Territory Codes for the United States and Canada](https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf) This value might be displayed on the cardholder’s statement.<br><br>When you do not include this value in your PIN debit request, the merchant name from your account is used.<br>**Important** This value must consist of English characters.<br><br>**Note** This field is supported only for businesses located in the U.S. or Canada.<br><br>Optional field for PIN debit credit or PIN debit purchase. |
| `Phone` | `string` | Optional | Merchant phone as contact information for CNP transactions<br><br>**Constraints**: *Maximum Length*: `13` |
| `Url` | `string` | Optional | Address of company's website provided by merchant<br><br>**Constraints**: *Maximum Length*: `255` |
| `CountryOfOrigin` | `string` | Optional | #### Visa Platform Connect<br><br>This field will indicate merchant country of origin<br><br>**Constraints**: *Maximum Length*: `2` |
| `StoreId` | `string` | Optional | The identifier of the store.<br><br>**Constraints**: *Maximum Length*: `50` |
| `StoreName` | `string` | Optional | The name of the store.<br><br>**Constraints**: *Maximum Length*: `50` |
| `CustomerServicePhoneNumber` | `string` | Optional | #### Visa Platform Connect<br><br>Indicates customer service phone number of Merchant.<br><br>**Constraints**: *Maximum Length*: `27` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDescriptor merchantDescriptor = new MerchantDescriptor
{
    Name = "name2",
    AlternateName = "alternateName0",
    Contact = "contact0",
    Address1 = "address10",
    Locality = "locality2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

