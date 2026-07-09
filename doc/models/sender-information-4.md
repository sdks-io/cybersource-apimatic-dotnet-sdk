
# Sender Information 4

*This model accepts additional fields of type object.*

## Structure

`SenderInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PostalCode` | `string` | Optional | Sender’s postal code. This field is conditional: it is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Maximum Length*: `10` |
| `FirstName` | `string` | Optional | First name of sender. This field is conditional: it is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Maximum Length*: `35` |
| `MiddleInitial` | `string` | Optional | Middle Initial of sender<br><br>**Constraints**: *Maximum Length*: `1` |
| `MiddleName` | `string` | Optional | This field contains the middle name of the entity funding the transaction.<br><br>**Constraints**: *Maximum Length*: `35` |
| `LastName` | `string` | Optional | Last name of sender. This field is conditional: it is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Maximum Length*: `35` |
| `Address1` | `string` | Optional | Street address of sender. This field is conditional: it is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | Second line of the sender's address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Locality` | `string` | Optional | City of sender. This field is conditional: it is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Maximum Length*: `25` |
| `AdministrativeArea` | `string` | Optional | Sender’s state. Use the **State, Province, and Territory Codes for the United States and Canada**. This field is conditional: it is required if in the United States or Canada, and transaction is using neither a Customer nor Payment Instrument token.<br><br>Value must be an ISO Standard State Code: [https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf](https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf)<br><br>**Constraints**: *Maximum Length*: `2` |
| `Country` | `string` | Optional | Country of sender. Check that this field contains 2 character alpha ISO 3166-1 standard values. This field is conditional: it is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `PaymentInformation` | [`PaymentInformation38`](../../doc/models/payment-information-38.md) | Optional | - |
| `ConsumerAuthentication` | [`ConsumerAuthentication1`](../../doc/models/consumer-authentication-1.md) | Optional | - |
| `PersonalIdentification` | [`PersonalIdentification32`](../../doc/models/personal-identification-32.md) | Optional | - |
| `ReferenceNumber` | `string` | Optional | Visa Direct(16 characters)  <br>If the transaction is a money transfer, pre-paid load, or credit card bill pay, and if the sender intends to fund the transaction with a non-financial instrument (for example, cash), a reference number unique to the sender is required.  <br>If the transaction is a funds disbursement, the field is required.<br><br>**Constraints**: *Maximum Length*: `19` |
| `Account` | [`Account17`](../../doc/models/account-17.md) | Optional | - |
| `AliasName` | `string` | Optional | Sender's alias name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `CountryOfBirth` | `string` | Optional | Account Owner Country of Birth.<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `DateOfBirth` | `string` | Optional | Sender’s date of birth. Format: YYYYMMDD.<br><br>**Constraints**: *Maximum Length*: `8` |
| `Email` | `string` | Optional | Account Owner email address<br><br>**Constraints**: *Maximum Length*: `150` |
| `Name` | `string` | Optional | Name of sender. Use this field if the sender is a business.<br><br>**Constraints**: *Maximum Length*: `24` |
| `Nationality` | `string` | Optional | Account Owner Nationality<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `Occupation` | `string` | Optional | Account Owner Occupation.<br><br>**Constraints**: *Maximum Length*: `50` |
| `PhoneNumber` | `string` | Optional | Sender’s phone number.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Type` | `string` | Optional | This field identifies if the sender is a business or an individual.<br><br>The valid values are:<br><br>• `B` (Business)  <br>• `I` (Individual)<br><br>**Constraints**: *Pattern*: `^(\s{0,1}\|.{1})$` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SenderInformation4 senderInformation4 = new SenderInformation4
{
    PostalCode = "postalCode2",
    FirstName = "firstName4",
    MiddleInitial = "middleInitial8",
    MiddleName = "middleName8",
    LastName = "lastName4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

