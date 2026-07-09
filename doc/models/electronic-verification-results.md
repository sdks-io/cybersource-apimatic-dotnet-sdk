
# Electronic Verification Results

*This model accepts additional fields of type object.*

## Structure

`ElectronicVerificationResults`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Mapped Electronic Verification response code for the customer’s name.<br><br>**Constraints**: *Maximum Length*: `1` |
| `CodeRaw` | `string` | Optional | Raw Electronic Verification response code from the processor for the customer’s last name<br><br>**Constraints**: *Maximum Length*: `1` |
| `Email` | `string` | Optional | Mapped Electronic Verification response code for the customer’s email address.<br><br>**Constraints**: *Maximum Length*: `1` |
| `EmailRaw` | `string` | Optional | Raw Electronic Verification response code from the processor for the customer’s email address.<br><br>**Constraints**: *Maximum Length*: `1` |
| `PhoneNumber` | `string` | Optional | Mapped Electronic Verification response code for the customer’s phone number.<br><br>**Constraints**: *Maximum Length*: `1` |
| `PhoneNumberRaw` | `string` | Optional | Raw Electronic Verification response code from the processor for the customer’s phone number.<br><br>**Constraints**: *Maximum Length*: `1` |
| `PostalCode` | `string` | Optional | Mapped Electronic Verification response code for the customer’s postal code.<br><br>**Constraints**: *Maximum Length*: `1` |
| `PostalCodeRaw` | `string` | Optional | Raw Electronic Verification response code from the processor for the customer’s postal code.<br><br>**Constraints**: *Maximum Length*: `1` |
| `Street` | `string` | Optional | Mapped Electronic Verification response code for the customer’s street address.<br><br>**Constraints**: *Maximum Length*: `1` |
| `StreetRaw` | `string` | Optional | Raw Electronic Verification response code from the processor for the customer’s street address.<br><br>**Constraints**: *Maximum Length*: `1` |
| `Name` | `string` | Optional | #### Visa Platform Connect<br><br>Mapped Electronic Verification response code for the customer’s name.<br><br>Valid values :<br><br>'Y'   Yes, the data Matches<br>'N'   No Match<br>'O'   Partial Match<br><br>**Constraints**: *Maximum Length*: `30` |
| `NameRaw` | `string` | Optional | #### Visa Platform Connect<br><br>Raw Electronic Verification response code from the processor for the customer’s name.<br><br>Valid values :<br><br>'01'     Match<br>'50'     Partial Match<br>'99'     No Match<br><br>**Constraints**: *Maximum Length*: `30` |
| `FirstNameRaw` | `string` | Optional | #### Visa Platform Connect<br><br>Raw electronic verification response code from the processor for the customer’s first name.<br><br>Valid values :<br><br>'01'     Match<br>'50'     Partial Match<br>'99'     No Match<br><br>**Constraints**: *Maximum Length*: `2` |
| `FirstName` | `string` | Optional | #### Visa Platform Connect<br><br>Mapped electronic verification response code from the processor for the customer’s first name.<br><br>Valid values :<br><br>'Y'   Yes, the data Matches<br>'N'   No Match<br>'O'   Partial Match<br><br>**Constraints**: *Maximum Length*: `1` |
| `MiddleNameRaw` | `string` | Optional | #### Visa Platform Connect<br><br>Raw electronic verification response code from the processor for the customer’s middle name.<br><br>Valid values :<br><br>'01'     Match<br>'50'     Partial Match<br>'99'     No Match<br><br>**Constraints**: *Maximum Length*: `2` |
| `MiddleName` | `string` | Optional | #### Visa Platform Connect<br><br>Mapped electronic verification response code from the processor for the customer’s middle name.<br><br>Valid values :<br><br>'Y'   Yes, the data Matches<br>'N'   No Match<br>'O'   Partial Match<br><br>**Constraints**: *Maximum Length*: `1` |
| `LastNameRaw` | `string` | Optional | #### Visa Platform Connect<br><br>Raw electronic verification response code from the processor for the customer’s last name.<br><br>Valid values :<br><br>'01'     Match<br>'50'     Partial Match<br>'99'     No Match<br><br>**Constraints**: *Maximum Length*: `2` |
| `LastName` | `string` | Optional | #### Visa Platform Connect<br><br>Mapped electronic verification response code from the processor for the customer’s last name.<br><br>Valid values :<br><br>'Y'   Yes, the data Matches<br>'N'   No Match<br>'O'   Partial Match<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ElectronicVerificationResults electronicVerificationResults = new ElectronicVerificationResults
{
    Code = "code8",
    CodeRaw = "codeRaw4",
    Email = "email6",
    EmailRaw = "emailRaw8",
    PhoneNumber = "phoneNumber0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

