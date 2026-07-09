
# Create Standard or Classic Subscription Exception

Error Bean

*This model accepts additional fields of type object.*

## Structure

`CreateStandardOrClassicSubscriptionException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Required | Error code |
| `Message` | `string` | Required | Error message |
| `LocalizationKey` | `string` | Optional | Localization Key Name |
| `CorrelationId` | `string` | Optional | Correlation Id |
| `Detail` | `string` | Optional | Error Detail |
| `Fields` | [`List<Field>`](../../doc/models/field.md) | Optional | Error fields List |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is CreateStandardOrClassicSubscriptionException)
    {
        // TODO: Handle CreateStandardOrClassicSubscriptionException
        Console.WriteLine(e.Message);
    }
}
```

