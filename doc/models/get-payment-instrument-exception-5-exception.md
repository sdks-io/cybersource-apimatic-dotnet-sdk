
# Get Payment Instrument Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`GetPaymentInstrumentException5Exception`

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
    if (e is GetPaymentInstrumentException5Exception)
    {
        // TODO: Handle GetPaymentInstrumentException5Exception
        Console.WriteLine(e.Message);
    }
}
```

