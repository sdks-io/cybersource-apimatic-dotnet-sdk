
# Post Tokenized Card Delete Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenizedCardDeleteException5Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms410ResponseError>`](../../doc/models/tms-410-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PostTokenizedCardDeleteException5Exception)
    {
        // TODO: Handle PostTokenizedCardDeleteException5Exception
        Console.WriteLine(e.Message);
    }
}
```

