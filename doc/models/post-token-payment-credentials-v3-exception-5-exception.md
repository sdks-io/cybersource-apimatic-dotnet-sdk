
# Post Token Payment Credentials V3 Exception 5 Exception

*This model accepts additional fields of type object.*

## Structure

`PostTokenPaymentCredentialsV3Exception5Exception`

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
    if (e is PostTokenPaymentCredentialsV3Exception5Exception)
    {
        // TODO: Handle PostTokenPaymentCredentialsV3Exception5Exception
        Console.WriteLine(e.Message);
    }
}
```

