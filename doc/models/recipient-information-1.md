
# Recipient Information 1

*This model accepts additional fields of type object.*

## Structure

`RecipientInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | First name of recipient of the funds.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 35 characters including spaces.<br>* Required for POW on Barclays<br><br>**Constraints**: *Maximum Length*: `35` |
| `LastName` | `string` | Optional | Last name of recipient of the funds.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 35 characters including spaces.<br>* Required for POW on Barclays<br><br>**Constraints**: *Maximum Length*: `35` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecipientInformation1 recipientInformation1 = new RecipientInformation1
{
    FirstName = "firstName0",
    LastName = "lastName8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

