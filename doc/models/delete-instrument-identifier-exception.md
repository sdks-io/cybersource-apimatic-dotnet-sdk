
# Delete Instrument Identifier Exception

*This model accepts additional fields of type object.*

## Structure

`DeleteInstrumentIdentifierException`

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
    if (e is DeleteInstrumentIdentifierException)
    {
        // TODO: Handle DeleteInstrumentIdentifierException
        Console.WriteLine(e.Message);
    }
}
```

