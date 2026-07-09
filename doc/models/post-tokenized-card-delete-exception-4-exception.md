
# Post Tokenized Card Delete Exception 4 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenizedCardDeleteException4Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Error1>`](../../doc/models/error-1.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PostTokenizedCardDeleteException4Exception)
    {
        // TODO: Handle PostTokenizedCardDeleteException4Exception
        Console.WriteLine(e.Message);
    }
}
```

