
# Get File Exception

Error Bean

*This model accepts additional fields of type object.*

## Structure

`GetFileException`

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
    if (e is GetFileException)
    {
        // TODO: Handle GetFileException
        Console.WriteLine(e.Message);
    }
}
```

