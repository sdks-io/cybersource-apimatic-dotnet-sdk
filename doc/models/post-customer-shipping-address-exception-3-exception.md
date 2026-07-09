
# Post Customer Shipping Address Exception 3 Exception

*This model accepts additional fields of type object.*

## Structure

`PostCustomerShippingAddressException3Exception`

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
    if (e is PostCustomerShippingAddressException3Exception)
    {
        // TODO: Handle PostCustomerShippingAddressException3Exception
        Console.WriteLine(e.Message);
    }
}
```

