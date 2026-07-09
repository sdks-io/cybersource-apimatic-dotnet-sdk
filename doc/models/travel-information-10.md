
# Travel Information 10

*This model accepts additional fields of type object.*

## Structure

`TravelInformation10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Legs` | [`List<Leg5>`](../../doc/models/leg-5.md) | Optional | - |
| `NumberOfPassengers` | `int?` | Optional | Number of passengers for whom the ticket was issued.<br>If you do not include this field in your request, CyberSource uses a default value of 1.<br>Required for American Express SafeKey (U.S.) for travel-related requests. |
| `Passengers` | [`List<Passenger3>`](../../doc/models/passenger-3.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

TravelInformation10 travelInformation10 = new TravelInformation10
{
    Legs = new List<Leg5>
    {
        new Leg5
        {
            Origination = "origination4",
            Destination = "destination4",
            CarrierCode = "carrierCode6",
            DepartureDate = "departureDate8",
            DepartureTime = 164,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    NumberOfPassengers = 240,
    Passengers = new List<Passenger3>
    {
        new Passenger3
        {
            FirstName = "firstName6",
            LastName = "lastName2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Passenger3
        {
            FirstName = "firstName6",
            LastName = "lastName2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

