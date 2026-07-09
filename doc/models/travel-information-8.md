
# Travel Information 8

*This model accepts additional fields of type object.*

## Structure

`TravelInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Agency` | [`Agency5`](../../doc/models/agency-5.md) | Optional | - |
| `JourneyType` | `string` | Optional | The type of journey. |
| `ActualFinalDestination` | `string` | Optional | The actual final destination of the travel. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TravelInformation8 travelInformation8 = new TravelInformation8
{
    Agency = new Agency5
    {
        StartDate = "startDate4",
        EndDate = "endDate8",
        ChangeOfGuest = "changeOfGuest6",
        CountryCode = "countryCode8",
        Locality = "locality6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    JourneyType = "journeyType4",
    ActualFinalDestination = "actualFinalDestination6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

