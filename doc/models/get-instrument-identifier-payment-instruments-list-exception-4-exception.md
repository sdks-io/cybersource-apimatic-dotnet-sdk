
# Get Instrument Identifier Payment Instruments List Exception 4 Exception

*This model accepts additional fields of type object.*

## Structure

`GetInstrumentIdentifierPaymentInstrumentsListException4Exception`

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
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException4Exception)
    {
        // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException4Exception
        Console.WriteLine(e.Message);
    }
}
```

