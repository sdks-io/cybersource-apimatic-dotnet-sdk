
# Delete Payment Instrument Exception 4 Exception

*This model accepts additional fields of type object.*

## Structure

`DeletePaymentInstrumentException4Exception`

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
    if (e is DeletePaymentInstrumentException4Exception)
    {
        // TODO: Handle DeletePaymentInstrumentException4Exception
        Console.WriteLine(e.Message);
    }
}
```

