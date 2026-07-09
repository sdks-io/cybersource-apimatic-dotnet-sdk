
# Risk V1 Authentication Results Post 400 Response Exception

*This model accepts additional fields of type object.*

## Structure

`RiskV1AuthenticationResultsPost400ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `Status` | `string` | Optional | The status for payerAuthentication 400 enroll and validate calls. Value is:<br><br>- `INVALID_REQUEST` |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible Values:<br><br>- `MISSING_FIELD`<br>- `INVALID_DATA` |
| `Message` | `string` | Optional | The message describing the reason of the status. Value is:<br><br>- Encountered a Payer Authentication problem. Payer could not be authenticated. |
| `Details` | [`List<Detail>`](../../doc/models/detail.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is RiskV1AuthenticationResultsPost400ResponseException)
    {
        // TODO: Handle RiskV1AuthenticationResultsPost400ResponseException
        Console.WriteLine(e.Message);
    }
}
```

