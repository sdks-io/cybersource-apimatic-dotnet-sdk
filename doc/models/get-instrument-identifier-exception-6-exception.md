
# Get Instrument Identifier Exception 6 Exception

*This model accepts additional fields of type object.*

## Structure

`GetInstrumentIdentifierException6Exception`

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
    if (e is GetInstrumentIdentifierException6Exception)
    {
        // TODO: Handle GetInstrumentIdentifierException6Exception
        Console.WriteLine(e.Message);
    }
}
```

