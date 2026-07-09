
# Comment Decision Manager Case Exception 4 Exception

*This model accepts additional fields of type object.*

## Structure

`CommentDecisionManagerCaseException4Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `Status` | `string` | Optional | The status of the submitted transaction.<br>Possible values:<br><br>- `SERVER_ERROR` |
| `Reason` | `string` | Optional | The reason of the status.<br>Possible Values:<br><br>- `SYSTEM_ERROR` |
| `Message` | `string` | Optional | Underlying service error with exception. |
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
    if (e is CommentDecisionManagerCaseException4Exception)
    {
        // TODO: Handle CommentDecisionManagerCaseException4Exception
        Console.WriteLine(e.Message);
    }
}
```

