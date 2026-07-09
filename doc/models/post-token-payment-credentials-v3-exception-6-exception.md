
# Post Token Payment Credentials V3 Exception 6 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenPaymentCredentialsV3Exception6Exception`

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
    if (e is PostTokenPaymentCredentialsV3Exception6Exception)
    {
        // TODO: Handle PostTokenPaymentCredentialsV3Exception6Exception
        Console.WriteLine(e.Message);
    }
}
```

