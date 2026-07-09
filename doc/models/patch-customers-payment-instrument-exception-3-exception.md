
# Patch Customers Payment Instrument Exception 3 Exception

*This model accepts additional fields of type object.*

## Structure

`PatchCustomersPaymentInstrumentException3Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms404ResponseError>`](../../doc/models/tms-404-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PatchCustomersPaymentInstrumentException3Exception)
    {
        // TODO: Handle PatchCustomersPaymentInstrumentException3Exception
        Console.WriteLine(e.Message);
    }
}
```

