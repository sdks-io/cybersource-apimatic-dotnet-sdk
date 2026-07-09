
# Post Instrument Identifier Enrollment Exception 6 Exception

*This model accepts additional fields of type object.*

## Structure

`PostInstrumentIdentifierEnrollmentException6Exception`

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
    if (e is PostInstrumentIdentifierEnrollmentException6Exception)
    {
        // TODO: Handle PostInstrumentIdentifierEnrollmentException6Exception
        Console.WriteLine(e.Message);
    }
}
```

