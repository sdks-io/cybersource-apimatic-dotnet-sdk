
# Post Tokenized Card Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenizedCardException5Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms500ResponseError>`](../../doc/models/tms-500-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PostTokenizedCardException5Exception)
    {
        // TODO: Handle PostTokenizedCardException5Exception
        Console.WriteLine(e.Message);
    }
}
```

