
# Delete Customer Payment Instrument Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`DeleteCustomerPaymentInstrumentException5Exception`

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
    if (e is DeleteCustomerPaymentInstrumentException5Exception)
    {
        // TODO: Handle DeleteCustomerPaymentInstrumentException5Exception
        Console.WriteLine(e.Message);
    }
}
```

