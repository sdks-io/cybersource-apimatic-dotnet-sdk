
# Agency 5

*This model accepts additional fields of type object.*

## Structure

`Agency5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StartDate` | `string` | Optional | The start date of the agency's service. |
| `EndDate` | `string` | Optional | The end date of the agency's service. |
| `ChangeOfGuest` | `string` | Optional | Indicates if there is a change of guest. |
| `CountryCode` | `string` | Optional | The country code of the agency. |
| `Locality` | `string` | Optional | The locality of the agency. |
| `PostalCode` | `string` | Optional | The postal code of the agency. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Agency5 agency5 = new Agency5
{
    StartDate = "startDate2",
    EndDate = "endDate4",
    ChangeOfGuest = "changeOfGuest2",
    CountryCode = "countryCode2",
    Locality = "locality2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

