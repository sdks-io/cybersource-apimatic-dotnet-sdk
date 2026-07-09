
# Post Token Payment Credentials Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenPaymentCredentialsException5Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Error4>`](../../doc/models/error-4.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PostTokenPaymentCredentialsException5Exception)
    {
        // TODO: Handle PostTokenPaymentCredentialsException5Exception
        Console.WriteLine(e.Message);
    }
}
```

