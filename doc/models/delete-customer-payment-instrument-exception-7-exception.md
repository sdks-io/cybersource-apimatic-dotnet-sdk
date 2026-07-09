
# Delete Customer Payment Instrument Exception 7 Exception

*This model accepts additional fields of type object.*

## Structure

`DeleteCustomerPaymentInstrumentException7Exception`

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
    if (e is DeleteCustomerPaymentInstrumentException7Exception)
    {
        // TODO: Handle DeleteCustomerPaymentInstrumentException7Exception
        Console.WriteLine(e.Message);
    }
}
```

