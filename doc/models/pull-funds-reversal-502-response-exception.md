
# Pull Funds Reversal 502 Response Exception

*This model accepts additional fields of type object.*

## Structure

`PullFundsReversal502ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | A unique identification number to identify the submitted request. It is also appended to the endpoint of the resource.<br><br>**Constraints**: *Maximum Length*: `26` |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC.<br>Format: `YYYY-MM-DDThh:mm:ssZ`<br><br>**Example**<br>`2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time.<br>The `Z` indicates UTC.<br><br>**Constraints**: *Minimum Length*: `20`, *Maximum Length*: `20` |
| `Status` | `string` | Optional | Possible values:<br><br>- SERVER_ERROR |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- SYSTEM_ERROR<br>- SERVICE_TIMEOUT |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above.<br><br>Possible values:<br><br>- Error - General system failure.<br>- The request was received, but a service did not finish running in time. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PullFundsReversal502ResponseException)
    {
        // TODO: Handle PullFundsReversal502ResponseException
        Console.WriteLine(e.Message);
    }
}
```

