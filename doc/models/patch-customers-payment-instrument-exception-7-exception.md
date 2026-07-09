
# Patch Customers Payment Instrument Exception 7 Exception

*This model accepts additional fields of type object.*

## Structure

`PatchCustomersPaymentInstrumentException7Exception`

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
    if (e is PatchCustomersPaymentInstrumentException7Exception)
    {
        // TODO: Handle PatchCustomersPaymentInstrumentException7Exception
        Console.WriteLine(e.Message);
    }
}
```

