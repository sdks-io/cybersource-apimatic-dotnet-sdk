
# Pts V1 Transaction Batches Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`PtsV1TransactionBatchesGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionBatches` | [`List<TransactionBatch>`](../../doc/models/transaction-batch.md) | Optional | - |
| `Links` | [`Links17`](../../doc/models/links-17.md) | Optional | - |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

PtsV1TransactionBatchesGet200Response ptsV1TransactionBatchesGet200Response = new PtsV1TransactionBatchesGet200Response
{
    TransactionBatches = new List<TransactionBatch>
    {
        new TransactionBatch
        {
            Id = "id0",
            UploadDate = "uploadDate2",
            CompletionDate = "completionDate0",
            TransactionCount = 94,
            AcceptedTransactionCount = 38,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new TransactionBatch
        {
            Id = "id0",
            UploadDate = "uploadDate2",
            CompletionDate = "completionDate0",
            TransactionCount = 94,
            AcceptedTransactionCount = 38,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new TransactionBatch
        {
            Id = "id0",
            UploadDate = "uploadDate2",
            CompletionDate = "completionDate0",
            TransactionCount = 94,
            AcceptedTransactionCount = 38,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Links = new Links17
    {
        Self = new Self17
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SubmitTimeUtc = "submitTimeUtc8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

