
# Pull Funds Reversal 404 Response Exception

*This model accepts additional fields of type object.*

## Structure

`PullFundsReversal404ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | A unique identification number to identify the submitted request. It is also appended to the endpoint of the resource.<br><br>**Constraints**: *Maximum Length*: `26` |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC.<br>Format: `YYYY-MM-DDThh:mm:ssZ`<br><br>**Example**<br>`2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time.<br>The `Z` indicates UTC.<br><br>**Constraints**: *Minimum Length*: `20`, *Maximum Length*: `20` |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- NOT_FOUND |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above.<br><br>Possible values:<br><br>- The requested resource does not exist |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PullFundsReversal404ResponseException)
    {
        // TODO: Handle PullFundsReversal404ResponseException
        Console.WriteLine(e.Message);
    }
}
```

