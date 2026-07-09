
# Recipient Information 2

*This model accepts additional fields of type object.*

## Structure

`RecipientInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountId` | `string` | Optional | The account ID of the recipient. |
| `CreateDate` | `string` | Optional | The date when the recipient's account was created. |
| `Email` | `string` | Optional | The email address of the recipient |
| `CountryCode` | `string` | Optional | The country code of the recipient. |
| `BusinessName` | `string` | Optional | The business name of the recipient. |
| `RiskPopularityScore` | `string` | Optional | The risk popularity score of the recipient. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecipientInformation2 recipientInformation2 = new RecipientInformation2
{
    AccountId = "accountId4",
    CreateDate = "createDate0",
    Email = "email2",
    CountryCode = "countryCode0",
    BusinessName = "businessName2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

