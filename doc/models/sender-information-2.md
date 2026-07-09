
# Sender Information 2

*This model accepts additional fields of type object.*

## Structure

`SenderInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`Account14`](../../doc/models/account-14.md) | Optional | - |
| `FirstName` | `string` | Optional | The first name of the sender. |
| `LastName` | `string` | Optional | The last name of the sender. |
| `Email` | `string` | Optional | The email address of the sender. |
| `PhoneNumber` | `string` | Optional | The phone number of the sender. |
| `CountryCode` | `string` | Optional | The country code of the sender. |
| `CreateDate` | `string` | Optional | The date when the sender's account was created. |
| `PostalCode` | `string` | Optional | The postal code of the sender. |
| `RiskPopularityScore` | `string` | Optional | The risk popularity score of the sender. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SenderInformation2 senderInformation2 = new SenderInformation2
{
    Account = new Account14
    {
        Number = "number8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    FirstName = "firstName0",
    LastName = "lastName8",
    Email = "email2",
    PhoneNumber = "phoneNumber6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

