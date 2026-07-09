
# Pts V1 Transaction Batch Details Get 502 Response Exception

*This model accepts additional fields of type object.*

## Structure

`PtsV1TransactionBatchDetailsGet502ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ErrorInformation` | [`ErrorInformation12`](../../doc/models/error-information-12.md) | Optional | - |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PtsV1TransactionBatchDetailsGet502ResponseException)
    {
        // TODO: Handle PtsV1TransactionBatchDetailsGet502ResponseException
        Console.WriteLine(e.Message);
    }
}
```

