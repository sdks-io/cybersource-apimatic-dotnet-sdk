
# Tokenize Exception 2 Exception

*This model accepts additional fields of type object.*

## Structure

`TokenizeException2Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms403ResponseError>`](../../doc/models/tms-403-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is TokenizeException2Exception)
    {
        // TODO: Handle TokenizeException2Exception
        Console.WriteLine(e.Message);
    }
}
```

