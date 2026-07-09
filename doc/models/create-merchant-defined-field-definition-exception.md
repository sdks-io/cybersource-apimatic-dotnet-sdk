
# Create Merchant Defined Field Definition Exception

*This model accepts additional fields of type object.*

## Structure

`CreateMerchantDefinedFieldDefinitionException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `string` | Optional | The time the response was submitted |
| `Status` | `int?` | Optional | The status code of the response |
| `Reason` | `string` | Optional | The reason for the response |
| `Message` | `string` | Optional | The message of the response |
| `Details` | [`List<Detail169>`](../../doc/models/detail-169.md) | Optional | The details of the validation error |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is CreateMerchantDefinedFieldDefinitionException)
    {
        // TODO: Handle CreateMerchantDefinedFieldDefinitionException
        Console.WriteLine(e.Message);
    }
}
```

