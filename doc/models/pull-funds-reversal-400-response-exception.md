
# Pull Funds Reversal 400 Response Exception

*This model accepts additional fields of type object.*

## Structure

`PullFundsReversal400ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | A unique identification number to identify the submitted request. It is also appended to the endpoint of the resource.<br><br>**Constraints**: *Maximum Length*: `26` |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC.<br>Format: `YYYY-MM-DDThh:mm:ssZ`<br><br>**Example**<br>`2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time.<br>The `Z` indicates UTC.<br><br>**Constraints**: *Minimum Length*: `20`, *Maximum Length*: `20` |
| `Status` | `string` | Optional | Possible values:<br><br>- INVALID_REQUEST |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- INVALID_DATA<br>- MISSING_FIELD<br>- INVALID_MERCHANT_CONFIGURATION<br>- INVALID_REQUEST<br>- INVALID_PAYMENT_ID<br>- TRANSACTION_ALREADY_SETTLED |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above.<br><br>Possible values:<br><br>- One or more fields in the request contains invalid data.<br>- The request is missing one or more required fields.<br>- Declined - There is a problem with your CyberSource merchant configuration.<br>- Decline - The transaction has already been settled or reversed. |
| `Details` | [`List<Detail103>`](../../doc/models/detail-103.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PullFundsReversal400ResponseException)
    {
        // TODO: Handle PullFundsReversal400ResponseException
        Console.WriteLine(e.Message);
    }
}
```

