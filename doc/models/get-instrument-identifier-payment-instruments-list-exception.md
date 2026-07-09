
# Get Instrument Identifier Payment Instruments List Exception

*This model accepts additional fields of type object.*

## Structure

`GetInstrumentIdentifierPaymentInstrumentsListException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms400ResponseError>`](../../doc/models/tms-400-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException)
    {
        // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException
        Console.WriteLine(e.Message);
    }
}
```

