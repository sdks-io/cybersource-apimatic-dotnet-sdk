
# Reporting V3 Payment Batch Summaries Get 200 Response 1 Exception

HTTP status code for client application

*This model accepts additional fields of type object.*

## Structure

`ReportingV3PaymentBatchSummariesGet200Response1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `DateTime` | Required | Time of request in UTC. |
| `Reason` | `string` | Required | Documented reason code |
| `Message` | `string` | Required | Short descriptive message to the user. |
| `Details` | [`List<Detail131>`](../../doc/models/detail-131.md) | Required | Error field list |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is ReportingV3PaymentBatchSummariesGet200Response1Exception)
    {
        // TODO: Handle ReportingV3PaymentBatchSummariesGet200Response1Exception
        Console.WriteLine(e.Message);
    }
}
```

