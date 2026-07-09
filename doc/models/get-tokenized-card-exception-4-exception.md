
# Get Tokenized Card Exception 4 Exception

*This model accepts additional fields of type object.*

## Structure

`GetTokenizedCardException4Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms424ResponseError>`](../../doc/models/tms-424-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is GetTokenizedCardException4Exception)
    {
        // TODO: Handle GetTokenizedCardException4Exception
        Console.WriteLine(e.Message);
    }
}
```

