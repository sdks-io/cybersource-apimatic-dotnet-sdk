
# Post Token Payment Credentials V3 Exception 1 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenPaymentCredentialsV3Exception1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Errors` | [`List<Tms403ResponseError>`](../../doc/models/tms-403-response-error.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is PostTokenPaymentCredentialsV3Exception1Exception)
    {
        // TODO: Handle PostTokenPaymentCredentialsV3Exception1Exception
        Console.WriteLine(e.Message);
    }
}
```

