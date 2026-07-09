
# Pts V2 Payouts Post 400 Response Exception

*This model accepts additional fields of type object.*

## Structure

`PtsV2PayoutsPost400ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. `Format: YYYY-MM-DDThh:mm:ssZ`<br><br>Example 2016-08-11T22:47:57Z equals August 11, 2016, at 22:47:57 (10:47:57 p.m.). The T separates the date and the<br>time. The Z indicates UTC. |
| `Status` | `string` | Optional | The status of the submitted transaction. |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA<br>- DUPLICATE_REQUEST<br>- INVALID_CARD<br>- INVALID_MERCHANT_CONFIGURATION<br>- INVALID_AMOUNT |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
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
    if (e is PtsV2PayoutsPost400ResponseException)
    {
        // TODO: Handle PtsV2PayoutsPost400ResponseException
        Console.WriteLine(e.Message);
    }
}
```

