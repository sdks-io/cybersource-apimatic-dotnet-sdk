
# Delete Payment Instrument Exception 3 Exception

*This model accepts additional fields of type object.*

## Structure

`DeletePaymentInstrumentException3Exception`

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
    if (e is DeletePaymentInstrumentException3Exception)
    {
        // TODO: Handle DeletePaymentInstrumentException3Exception
        Console.WriteLine(e.Message);
    }
}
```

