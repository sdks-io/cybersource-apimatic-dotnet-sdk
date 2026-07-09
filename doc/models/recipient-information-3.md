
# Recipient Information 3

*This model accepts additional fields of type object.*

## Structure

`RecipientInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | First name of the recipient.  <br>This field is applicable for AFT & OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `MiddleName` | `string` | Optional | Middle name of the recipient.  <br>This field is applicable for AFT & OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `LastName` | `string` | Optional | Last name of the recipient.<br>This field is applicable for AFT & OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `Address1` | `string` | Optional | The street address of the recipient<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `Locality` | `string` | Optional | The city of the recipient.<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported.<br>Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `25` |
| `AdministrativeArea` | `string` | Optional | The state or province of the recipient.<br>This field is applicable for AFT and OCT transactions when the recipient country is US or CA. Else it is optional.<br><br>Must be a two character value<br><br>**Constraints**: *Maximum Length*: `2` |
| `Country` | `string` | Optional | The country associated with the address of the recipient.<br>This field is applicable for AFT and OCT transactions.<br><br>Must be a two character ISO country code.<br>For example, see [ISO Country Code](https://developer.cybersource.com/docs/cybs/en-us/country-codes/reference/all/na/country-codes/country-codes.html)<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `PostalCode` | `string` | Optional | Recipient postal code. Required only for FDCCompass.<br><br>**Constraints**: *Maximum Length*: `10` |
| `PhoneNumber` | `string` | Optional | Recipient phone number. Required only for FDCCompass.<br><br>**Constraints**: *Maximum Length*: `20` |
| `AliasName` | `string` | Optional | Account owner alias name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Nationality` | `string` | Optional | Account Owner Nationality<br><br>**Constraints**: *Maximum Length*: `10` |
| `CountryOfBirth` | `string` | Optional | Account Owner Country of Birth<br><br>**Constraints**: *Maximum Length*: `10` |
| `Occupation` | `string` | Optional | Account Owner Occupation<br><br>**Constraints**: *Maximum Length*: `50` |
| `Email` | `string` | Optional | Account Owner email address<br><br>**Constraints**: *Maximum Length*: `150` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecipientInformation3 recipientInformation3 = new RecipientInformation3
{
    FirstName = "firstName8",
    MiddleName = "middleName4",
    LastName = "lastName0",
    Address1 = "address14",
    Locality = "locality6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

