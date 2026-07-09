
# Generate Capture Context Exception

*This model accepts additional fields of type object.*

## Structure

`GenerateCaptureContextException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseStatus` | [`ResponseStatus`](../../doc/models/response-status.md) | Optional | - |
| `Links` | [`Links211`](../../doc/models/links-211.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is GenerateCaptureContextException)
    {
        // TODO: Handle GenerateCaptureContextException
        Console.WriteLine(e.Message);
    }
}
```

