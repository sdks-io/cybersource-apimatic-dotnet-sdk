
# Patch Instrument Identifier Exception 6 Exception

*This model accepts additional fields of type object.*

## Structure

`PatchInstrumentIdentifierException6Exception`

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
    if (e is PatchInstrumentIdentifierException6Exception)
    {
        // TODO: Handle PatchInstrumentIdentifierException6Exception
        Console.WriteLine(e.Message);
    }
}
```

