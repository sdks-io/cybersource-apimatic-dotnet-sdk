
# Subscriptions Id Payments Put Exception

*This model accepts additional fields of type object.*

## Structure

`SubscriptionsIdPaymentsPutException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `Status` | `string` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- INVALID_REQUEST |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA<br>- INVALID_MERCHANT_CONFIGURATION |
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
    if (e is SubscriptionsIdPaymentsPutException)
    {
        // TODO: Handle SubscriptionsIdPaymentsPutException
        Console.WriteLine(e.Message);
    }
}
```

