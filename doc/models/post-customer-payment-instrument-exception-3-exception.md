
# Post Customer Payment Instrument Exception 3 Exception

*This model accepts additional fields of type object.*

## Structure

`PostCustomerPaymentInstrumentException3Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Error1>`](../../doc/models/error-1.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PostCustomerPaymentInstrumentException3Exception)
    {
        // TODO: Handle PostCustomerPaymentInstrumentException3Exception
        Console.WriteLine(e.Message);
    }
}
```

