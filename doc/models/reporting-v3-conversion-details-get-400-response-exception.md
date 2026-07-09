
# Reporting V3 Conversion Details Get 400 Response Exception

HTTP status code for client application

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ConversionDetailsGet400ResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `DateTime` | Required | Time of request in UTC. |
| `Reason` | `string` | Required | Documented reason code |
| `Message` | `string` | Required | Short descriptive message to the user. |
| `Details` | [`List<Detail131>`](../../doc/models/detail-131.md) | Required | Error field list |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is ReportingV3ConversionDetailsGet400ResponseException)
    {
        // TODO: Handle ReportingV3ConversionDetailsGet400ResponseException
        Console.WriteLine(e.Message);
    }
}
```

