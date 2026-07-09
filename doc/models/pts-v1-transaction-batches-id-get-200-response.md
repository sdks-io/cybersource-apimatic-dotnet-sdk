
# Pts V1 Transaction Batches Id Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`PtsV1TransactionBatchesIdGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique identifier assigned to the batch file.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `8`, *Pattern*: `^[a-zA-Z0-9_+-]*$` |
| `UploadDate` | `string` | Optional | Date when the batch template was update. |
| `CompletionDate` | `string` | Optional | The date when the batch template processing completed. |
| `TransactionCount` | `int?` | Optional | Number of transactions in the transaction. |
| `AcceptedTransactionCount` | `int?` | Optional | Number of transactions accepted. |
| `RejectedTransactionCount` | `string` | Optional | Number of transactions rejected. |
| `Status` | `string` | Optional | The status of you batch template processing. |
| `Links` | [`Links18`](../../doc/models/links-18.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PtsV1TransactionBatchesIdGet200Response ptsV1TransactionBatchesIdGet200Response = new PtsV1TransactionBatchesIdGet200Response
{
    Id = "psy8s1d",
    UploadDate = "2018-01-01",
    CompletionDate = "2018-01-01",
    TransactionCount = 7534,
    AcceptedTransactionCount = 50013,
    RejectedTransactionCount = "2508",
    Status = "Completed",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

