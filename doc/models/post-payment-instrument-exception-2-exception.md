
# Post Payment Instrument Exception 2 Exception

*This model accepts additional fields of type object.*

## Structure

`PostPaymentInstrumentException2Exception`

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
    if (e is PostPaymentInstrumentException2Exception)
    {
        // TODO: Handle PostPaymentInstrumentException2Exception
        Console.WriteLine(e.Message);
    }
}
```

