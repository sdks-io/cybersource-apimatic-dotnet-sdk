
# Get Instrument Identifier Payment Instruments List Exception 2 Exception

*This model accepts additional fields of type object.*

## Structure

`GetInstrumentIdentifierPaymentInstrumentsListException2Exception`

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
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException2Exception)
    {
        // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException2Exception
        Console.WriteLine(e.Message);
    }
}
```

