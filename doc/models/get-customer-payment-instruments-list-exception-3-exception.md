
# Get Customer Payment Instruments List Exception 3 Exception

*This model accepts additional fields of type object.*

## Structure

`GetCustomerPaymentInstrumentsListException3Exception`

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
    if (e is GetCustomerPaymentInstrumentsListException3Exception)
    {
        // TODO: Handle GetCustomerPaymentInstrumentsListException3Exception
        Console.WriteLine(e.Message);
    }
}
```

