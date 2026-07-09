
# Delete Instrument Identifier Exception 6 Exception

*This model accepts additional fields of type object.*

## Structure

`DeleteInstrumentIdentifierException6Exception`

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
    if (e is DeleteInstrumentIdentifierException6Exception)
    {
        // TODO: Handle DeleteInstrumentIdentifierException6Exception
        Console.WriteLine(e.Message);
    }
}
```

