
# Post Token Payment Credentials Exception 2 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenPaymentCredentialsException2Exception`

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
    if (e is PostTokenPaymentCredentialsException2Exception)
    {
        // TODO: Handle PostTokenPaymentCredentialsException2Exception
        Console.WriteLine(e.Message);
    }
}
```

