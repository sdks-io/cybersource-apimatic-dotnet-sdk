
# Get Customer Payment Instruments List Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`GetCustomerPaymentInstrumentsListException5Exception`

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
    if (e is GetCustomerPaymentInstrumentsListException5Exception)
    {
        // TODO: Handle GetCustomerPaymentInstrumentsListException5Exception
        Console.WriteLine(e.Message);
    }
}
```

