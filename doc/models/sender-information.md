
# Sender Information

*This model accepts additional fields of type object.*

## Structure

`SenderInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | First name of the sender.<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported.Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `MiddleName` | `string` | Optional | Middle name of the sender.<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `LastName` | `string` | Optional | Last name of the sender.<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `Address1` | `string` | Optional | The street address of the sender.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported.<br>Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `Locality` | `string` | Optional | The city or locality of the sender.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported.<br>Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `25` |
| `AdministrativeArea` | `string` | Optional | The state or province of the sender.<br>This field is applicable for AFT transactions when the sender country is US or CA. Else it is optional.<br><br>Must be a two character value<br><br>**Constraints**: *Maximum Length*: `2` |
| `CountryCode` | `string` | Optional | The country associated with the address of the sender.<br>This field is applicable for AFT transactions.<br><br>Must be a two character ISO country code.<br>For example, see [ISO Country Code](https://developer.cybersource.com/docs/cybs/en-us/country-codes/reference/all/na/country-codes/country-codes.html)<br><br>**Constraints**: *Maximum Length*: `2` |
| `AliasName` | `string` | Optional | Sender's alias name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `ReferenceNumber` | `string` | Optional | This field is applicable for AFT transactions.<br><br>Contains a transaction reference number provided by the Merchant. Only alpha numeric values are supported.<br><br>**Constraints**: *Maximum Length*: `19` |
| `Account` | [`Account1`](../../doc/models/account-1.md) | Optional | - |
| `PostalCode` | `string` | Optional | Postal code of sender.<br><br>**Constraints**: *Maximum Length*: `10` |
| `TaxIdNumber` | `double?` | Optional | CPF or CNPJ of the cash-in recipient. "Cadastro de Pessoas Físicas", which translates to the "Natural Persons Register."<br>It is the individual taxpayer registry identification number in Brazil, similar to a Social Security Number (SSN) in the United States or a National Insurance Number in the UK. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SenderInformation senderInformation = new SenderInformation
{
    FirstName = "firstName2",
    MiddleName = "middleName4",
    LastName = "lastName0",
    Address1 = "address14",
    Locality = "locality6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

