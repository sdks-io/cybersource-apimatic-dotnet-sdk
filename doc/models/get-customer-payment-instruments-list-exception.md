
# Get Customer Payment Instruments List Exception

*This model accepts additional fields of type object.*

## Structure

`GetCustomerPaymentInstrumentsListException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms400ResponseError>`](../../doc/models/tms-400-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is GetCustomerPaymentInstrumentsListException)
    {
        // TODO: Handle GetCustomerPaymentInstrumentsListException
        Console.WriteLine(e.Message);
    }
}
```

