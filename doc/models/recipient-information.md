
# Recipient Information

*This model accepts additional fields of type object.*

## Structure

`RecipientInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountId` | `string` | Optional | Identifier for the recipient’s account.<br>This field is applicable for AFT transactions.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AccountType` | `string` | Optional | Identifies the recipient’s account type.<br>This field is applicable for AFT transactions.<br><br>Valid values are:<br><br>- `00` for Other<br>- `01` for Routing Transit Number (RTN) + Bank Account Number (BAN)<br>- `02` for International Bank Account Number (IBAN)<br>- `03` for Card Account<br>- `06` for Bank Account Number (BAN) + Bank Identification Code (BIC), also known as a SWIFT code<br><br>**Constraints**: *Maximum Length*: `2` |
| `FirstName` | `string` | Optional | First name of the recipient.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `MiddleName` | `string` | Optional | Middle name of the recipient.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `LastName` | `string` | Optional | Last name of the recipient.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `Address1` | `string` | Optional | The street address of the recipient<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdministrativeArea` | `string` | Optional | The state or province of the recipient.<br>This field is applicable for AFT transactions when the recipient country is US or CA. Else it is optional.<br><br>Must be a two character value<br><br>**Constraints**: *Maximum Length*: `2` |
| `PostalCode` | `string` | Optional | Partial postal code for the recipient’s address. For example, if the postal code is **NN5 7SG**, the value for<br>this field should be the first part of the postal code: **NN5**. This field is a _pass-through_, which means that<br>CyberSource does not verify the value or modify it in any way before sending it to the processor. If the field<br>is not required for the transaction, CyberSource does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Country` | `string` | Optional | The country associated with the address of the recipient.<br>This field is applicable for AFT and OCT transactions.<br><br>Must be a two character ISO country code.<br>For example, see [ISO Country Code](https://developer.cybersource.com/docs/cybs/en-us/country-codes/reference/all/na/country-codes/country-codes.html)<br><br>**Constraints**: *Maximum Length*: `2` |
| `DateOfBirth` | `string` | Optional | Recipient’s date of birth. **Format**: `YYYYMMDD`.<br><br>This field is a `pass-through`, which means that CyberSource ensures that the value is eight numeric characters<br>but otherwise does not verify the value or modify it in any way before sending it to the processor. If the field<br>is not required for the transaction, CyberSource does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `8` |
| `BeneficiaryId` | `string` | Optional | Only for e-wallets: ID, username, hash or anything uniquely identifying<br>the ultimate beneficiary.<br><br>**Constraints**: *Maximum Length*: `255` |
| `BeneficiaryName` | `string` | Optional | Only for e-wallets: The ultimate beneficiary’s full name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `BeneficiaryAddress` | `string` | Optional | Only for e-wallets: The ultimate beneficiary’s street address (street,<br>zip code, city), excluding the country. Example: “Main street 1, 12345,<br>Barcelona<br><br>**Constraints**: *Maximum Length*: `255` |
| `AliasName` | `string` | Optional | Account owner alias name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Nationality` | `string` | Optional | Account Owner Nationality<br><br>**Constraints**: *Maximum Length*: `10` |
| `CountryOfBirth` | `string` | Optional | Account Owner Country of Birth<br><br>**Constraints**: *Maximum Length*: `10` |
| `Occupation` | `string` | Optional | Account Owner Occupation<br><br>**Constraints**: *Maximum Length*: `50` |
| `Email` | `string` | Optional | Account Owner email address<br><br>**Constraints**: *Maximum Length*: `150` |
| `Locality` | `string` | Optional | The city of the recipient.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported.<br>Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `25` |
| `TaxIdNumber` | `double?` | Optional | CPF or CNPJ of the cash-in recipient. "Cadastro de Pessoas Físicas", which translates to the "Natural Persons Register."<br>It is the individual taxpayer registry identification number in Brazil, similar to a Social Security Number (SSN) in the United States or a National Insurance Number in the UK. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecipientInformation recipientInformation = new RecipientInformation
{
    AccountId = "accountId0",
    AccountType = "accountType0",
    FirstName = "firstName4",
    MiddleName = "middleName8",
    LastName = "lastName4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

