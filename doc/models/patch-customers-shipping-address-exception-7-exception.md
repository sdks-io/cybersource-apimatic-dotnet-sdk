
# Patch Customers Shipping Address Exception 7 Exception

*This model accepts additional fields of type object.*

## Structure

`PatchCustomersShippingAddressException7Exception`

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
    if (e is PatchCustomersShippingAddressException7Exception)
    {
        // TODO: Handle PatchCustomersShippingAddressException7Exception
        Console.WriteLine(e.Message);
    }
}
```

