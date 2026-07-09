
# Client Reference Information 49

*This model accepts additional fields of type object.*

## Structure

`ClientReferenceInformation49`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Merchant-generated order reference or tracking number. It is recommended that you send a unique value for each<br>transaction so that you can perform meaningful searches for the transaction.<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>#### PIN Debit<br><br>Requests for PIN debit reversals need to use the same merchant reference number that was used in the transaction that is being<br>reversed.<br><br>Required field for all PIN Debit requests (purchase, credit, and reversal).<br><br>#### FDC Nashville Global<br><br>Certain circumstances can cause the processor to truncate this value to 15 or 17 characters for Level II and Level III processing, which can cause a discrepancy between the value you submit and the value included in some processor reports.<br><br>**Constraints**: *Maximum Length*: `59` |
| `Comments` | `string` | Optional | Brief description of the order or any comment you wish to add to the order.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Partner` | [`Partner16`](../../doc/models/partner-16.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ClientReferenceInformation49 clientReferenceInformation49 = new ClientReferenceInformation49
{
    Code = "code6",
    Comments = "comments0",
    Partner = new Partner16
    {
        DeveloperId = "developerId0",
        SolutionId = "solutionId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

