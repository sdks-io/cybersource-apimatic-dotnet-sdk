
# Post Instrument Identifier Exception 2 Exception

*This model accepts additional fields of type object.*

## Structure

`PostInstrumentIdentifierException2Exception`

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
    if (e is PostInstrumentIdentifierException2Exception)
    {
        // TODO: Handle PostInstrumentIdentifierException2Exception
        Console.WriteLine(e.Message);
    }
}
```

