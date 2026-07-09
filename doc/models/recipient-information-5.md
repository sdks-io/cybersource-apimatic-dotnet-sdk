
# Recipient Information 5

*This model accepts additional fields of type object.*

## Structure

`RecipientInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AdministrativeArea` | `string` | Optional | Recipient's state. Use the State, Province, and Territory Codes for the United States and Canada.<br>Value must be an ISO Standard State Code:<br>https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf<br><br>**Constraints**: *Maximum Length*: `3` |
| `PostalCode` | `string` | Optional | Recipient's postal code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Country` | `string` | Optional | Recipient's country code. Check that this field contains 2-character alpha ISO 3166-1 standard values.<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `PersonalIdentification` | [`PersonalIdentification31`](../../doc/models/personal-identification-31.md) | Optional | - |
| `FirstName` | `string` | Optional | Recipient's first name.<br><br>**Constraints**: *Maximum Length*: `35` |
| `MiddleInitial` | `string` | Optional | Middle Initial of recipient.<br>This field is supported by FDC Compass.<br><br>**Constraints**: *Maximum Length*: `1` |
| `MiddleName` | `string` | Optional | Recipient’s middle name. This field is a pass through,<br>which means that CyberSource does not verify the value or modify it in any way before sending it to the processor.<br>If the field is not required for the transaction, CyberSource does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `LastName` | `string` | Optional | Recipient's last name. Conditional field. If `recipientInformation.sameAsSender` = `false`, this field is mandatory.<br><br>**Constraints**: *Maximum Length*: `35` |
| `Address1` | `string` | Optional | Street address of recipient. This field is conditional: it is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | Second line of the recipient's address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `BuildingNumber` | `string` | Optional | This field contains the house or the building number of the recipient address.<br><br>**Constraints**: *Maximum Length*: `16` |
| `Locality` | `string` | Optional | Recipient city.<br><br>**Constraints**: *Maximum Length*: `25` |
| `IdentificationNumber` | `string` | Optional | Government-issued identification number.<br><br>Conditional: This field is mandatory if the `processingInformation.businessApplicationId` is any of the following:<br><br>- `AA`<br>- `PP`<br>- `TU`<br>- `BI`<br>- `WT`<br>- `FT`<br>- and country code = `BR`, `AR`, `CO`, `PE`, in `recipientInformation.countryCode` (Argentina, Brazil, Colombia, and Peru)<br><br>**Constraints**: *Maximum Length*: `35` |
| `Type` | `string` | Optional | `B` for Business or `I` for individual.<br><br>Conditional:  If `recipientInformation.identificationNumber` is present, then this field is mandatory.<br><br>**Constraints**: *Maximum Length*: `1` |
| `Descriptor` | `string` | Optional | Recipient first name, this will be concatenated with the 4-digit originator abbreviation.<br><br>**Constraints**: *Maximum Length*: `25` |
| `AccountId` | `string` | Optional | Identifier for the recipient’s account.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AccountType` | `string` | Optional | Identifies the recipient’s account type. This field is applicable for AFT transactions.<br><br>Valid values are:<br><br>- `00` Other<br>- `01` Routing transit number (RTN) and bank account<br>- `02` IBAN<br>- `03` Card account<br>- `04` Email<br>- `05` Phone number<br>- `06` Bank account number (BAN) and bank identification code (BIC)<br>- `07` Wallet ID<br>- `08` Social network ID<br><br>**Constraints**: *Maximum Length*: `2` |
| `AliasName` | `string` | Optional | Account owner alias name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `CountryOfBirth` | `string` | Optional | Account Owner Country of Birth<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `DateOfBirth` | `string` | Optional | Recipient’s date of birth. Format: YYYYMMDD.<br><br>**Constraints**: *Maximum Length*: `8` |
| `Email` | `string` | Optional | Account Owner email address<br><br>**Constraints**: *Maximum Length*: `150` |
| `Nationality` | `string` | Optional | Account Owner Nationality<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `Occupation` | `string` | Optional | Account Owner Occupation<br><br>**Constraints**: *Maximum Length*: `50` |
| `StreetName` | `string` | Optional | This field contains the street name of the recipient's address.<br><br>**Constraints**: *Maximum Length*: `35` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecipientInformation5 recipientInformation5 = new RecipientInformation5
{
    AdministrativeArea = "administrativeArea0",
    PostalCode = "postalCode6",
    Country = "country8",
    PersonalIdentification = new PersonalIdentification31
    {
        IssuingCountry = "issuingCountry6",
        Id = "id8",
        Type = "type2",
        PersonalIdType = "personalIdType8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    FirstName = "firstName0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

