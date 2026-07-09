
# Pts V2 Update Order Patch 400 Response Exception

*This model accepts additional fields of type object.*

## Structure

`PtsV2UpdateOrderPatch400ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `Status` | `string` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- INVALID_REQUEST |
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
    if (e is PtsV2UpdateOrderPatch400ResponseException)
    {
        // TODO: Handle PtsV2UpdateOrderPatch400ResponseException
        Console.WriteLine(e.Message);
    }
}
```

