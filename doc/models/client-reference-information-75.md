
# Client Reference Information 75

*This model accepts additional fields of type object.*

## Structure

`ClientReferenceInformation75`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Merchant-generated order reference or tracking number. It is recommended that you send a unique value for each<br>transaction so that you can perform meaningful searches for the transaction.<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>#### PIN Debit<br><br>Requests for PIN debit reversals need to use the same merchant reference number that was used in the transaction that is being<br>reversed.<br><br>Required field for all PIN Debit requests (purchase, credit, and reversal).<br><br>#### FDC Nashville Global<br><br>Certain circumstances can cause the processor to truncate this value to 15 or 17 characters for Level II and Level III processing, which can cause a discrepancy between the value you submit and the value included in some processor reports.<br><br>**Constraints**: *Maximum Length*: `59` |
| `ApplicationVersion` | `string` | Optional | Version of the CyberSource application or integration used for a transaction. |
| `ApplicationName` | `string` | Optional | The name of the Connection Method client (such as Virtual Terminal or SOAP Toolkit API) that the merchant uses to send a transaction request to CyberSource. |
| `ApplicationUser` | `string` | Optional | The entity that is responsible for running the transaction and submitting the processing request to CyberSource. This could be a person, a system, or a connection method. |
| `Partner` | [`Partner33`](../../doc/models/partner-33.md) | Optional | - |
| `Comments` | `string` | Optional | Brief description of the order or any comment you wish to add to the order.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ClientReferenceInformation75 clientReferenceInformation75 = new ClientReferenceInformation75
{
    Code = "code0",
    ApplicationVersion = "applicationVersion2",
    ApplicationName = "applicationName6",
    ApplicationUser = "applicationUser4",
    Partner = new Partner33
    {
        SolutionId = "solutionId2",
        ThirdPartyCertificationNumber = "thirdPartyCertificationNumber6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

