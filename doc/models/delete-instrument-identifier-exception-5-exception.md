
# Delete Instrument Identifier Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`DeleteInstrumentIdentifierException5Exception`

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
    if (e is DeleteInstrumentIdentifierException5Exception)
    {
        // TODO: Handle DeleteInstrumentIdentifierException5Exception
        Console.WriteLine(e.Message);
    }
}
```

