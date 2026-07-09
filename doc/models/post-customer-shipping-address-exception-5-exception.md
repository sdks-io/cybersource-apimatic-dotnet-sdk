
# Post Customer Shipping Address Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`PostCustomerShippingAddressException5Exception`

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
    if (e is PostCustomerShippingAddressException5Exception)
    {
        // TODO: Handle PostCustomerShippingAddressException5Exception
        Console.WriteLine(e.Message);
    }
}
```

