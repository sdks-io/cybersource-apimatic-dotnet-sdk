
# Patch Customers Payment Instrument Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`PatchCustomersPaymentInstrumentException5Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Error7>`](../../doc/models/error-7.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PatchCustomersPaymentInstrumentException5Exception)
    {
        // TODO: Handle PatchCustomersPaymentInstrumentException5Exception
        Console.WriteLine(e.Message);
    }
}
```

