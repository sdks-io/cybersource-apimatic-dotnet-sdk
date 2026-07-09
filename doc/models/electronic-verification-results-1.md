
# Electronic Verification Results 1

*This model accepts additional fields of type object.*

## Structure

`ElectronicVerificationResults1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EmailRaw` | `string` | Optional | Raw Electronic Verification response code from the processor for the customer's email address.<br><br>Valid values:<br><br>- '1': Verified<br>- '2': Failed<br>- '3': Not performed<br><br>**Constraints**: *Maximum Length*: `1` |
| `FirstNameRaw` | `string` | Optional | Raw electronic verification response code from the processor for the customer's first name.<br><br>Valid values:<br><br>- '01': Match<br>- '50': Partial Match<br>- '99': No Match<br><br>**Constraints**: *Maximum Length*: `2` |
| `LastNameRaw` | `string` | Optional | Raw electronic verification response code from the processor for the customer's last name.<br><br>Valid values:<br><br>- '01': Match<br>- '50': Partial Match<br>- '99': No Match<br><br>**Constraints**: *Maximum Length*: `2` |
| `MiddleNameRaw` | `string` | Optional | Raw electronic verification response code from the processor for the customer's middle name.<br><br>Valid values:<br><br>- '01': Match<br>- '50': Partial Match<br>- '99': No Match<br><br>**Constraints**: *Maximum Length*: `2` |
| `NameRaw` | `string` | Optional | Raw Electronic Verification response code from the processor for the customer's name.<br><br>Valid values:<br><br>- '01': Match<br>- '50': Partial Match<br>- '99': No Match<br><br>**Constraints**: *Maximum Length*: `2` |
| `PhoneNumberRaw` | `string` | Optional | Raw Electronic Verification response code from the processor for the customer's phone number.<br><br>Valid values:<br><br>- '1': Verified<br>- '2': Failed<br>- '3': Not performed<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ElectronicVerificationResults1 electronicVerificationResults1 = new ElectronicVerificationResults1
{
    EmailRaw = "emailRaw8",
    FirstNameRaw = "firstNameRaw4",
    LastNameRaw = "lastNameRaw2",
    MiddleNameRaw = "middleNameRaw2",
    NameRaw = "nameRaw0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

