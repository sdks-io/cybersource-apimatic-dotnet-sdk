
# Patch Customers Payment Instrument Exception 6 Exception

*This model accepts additional fields of type object.*

## Structure

`PatchCustomersPaymentInstrumentException6Exception`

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
    if (e is PatchCustomersPaymentInstrumentException6Exception)
    {
        // TODO: Handle PatchCustomersPaymentInstrumentException6Exception
        Console.WriteLine(e.Message);
    }
}
```

