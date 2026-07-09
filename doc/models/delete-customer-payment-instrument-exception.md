
# Delete Customer Payment Instrument Exception

*This model accepts additional fields of type object.*

## Structure

`DeleteCustomerPaymentInstrumentException`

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
    if (e is DeleteCustomerPaymentInstrumentException)
    {
        // TODO: Handle DeleteCustomerPaymentInstrumentException
        Console.WriteLine(e.Message);
    }
}
```

