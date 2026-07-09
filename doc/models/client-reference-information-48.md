
# Client Reference Information 48

*This model accepts additional fields of type object.*

## Structure

`ClientReferenceInformation48`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Merchant-generated order reference or tracking number. It is recommended that you send a unique value for each<br>transaction so that you can perform meaningful searches for the transaction.<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>#### PIN Debit<br><br>Requests for PIN debit reversals need to use the same merchant reference number that was used in the transaction that is being<br>reversed.<br><br>Required field for all PIN Debit requests (purchase, credit, and reversal).<br><br>#### FDC Nashville Global<br><br>Certain circumstances can cause the processor to truncate this value to 15 or 17 characters for Level II and Level III processing, which can cause a discrepancy between the value you submit and the value included in some processor reports.<br><br>**Constraints**: *Maximum Length*: `59` |
| `PausedRequestId` | `string` | Optional | Used to resume a transaction that was paused for an order modification rule to allow for payer authentication to complete. To resume and continue with the authorization/decision service flow, call the services and include the request id from the prior decision call.<br><br>**Constraints**: *Maximum Length*: `26` |
| `Comments` | `string` | Optional | Brief description of the order or any comment you wish to add to the order.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Partner` | [`Partner16`](../../doc/models/partner-16.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ClientReferenceInformation48 clientReferenceInformation48 = new ClientReferenceInformation48
{
    Code = "code4",
    PausedRequestId = "pausedRequestId2",
    Comments = "comments8",
    Partner = new Partner16
    {
        DeveloperId = "developerId0",
        SolutionId = "solutionId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

