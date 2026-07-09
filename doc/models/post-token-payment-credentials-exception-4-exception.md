
# Post Token Payment Credentials Exception 4 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenPaymentCredentialsException4Exception`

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
    if (e is PostTokenPaymentCredentialsException4Exception)
    {
        // TODO: Handle PostTokenPaymentCredentialsException4Exception
        Console.WriteLine(e.Message);
    }
}
```

