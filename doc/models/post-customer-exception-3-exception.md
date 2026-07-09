
# Post Customer Exception 3 Exception

*This model accepts additional fields of type object.*

## Structure

`PostCustomerException3Exception`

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
    if (e is PostCustomerException3Exception)
    {
        // TODO: Handle PostCustomerException3Exception
        Console.WriteLine(e.Message);
    }
}
```

