
# Post Token Payment Credentials Exception 3 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenPaymentCredentialsException3Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms410ResponseError>`](../../doc/models/tms-410-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PostTokenPaymentCredentialsException3Exception)
    {
        // TODO: Handle PostTokenPaymentCredentialsException3Exception
        Console.WriteLine(e.Message);
    }
}
```

