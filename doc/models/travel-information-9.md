
# Travel Information 9

*This model accepts additional fields of type object.*

## Structure

`TravelInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActualFinalDestination` | `string` | Optional | IATA Code for the actual final destination that the customer intends to travel to.<br>It should be a destination on the completeRoute.<br><br>**Constraints**: *Maximum Length*: `3` |
| `CompleteRoute` | `string` | Optional | Concatenation of individual travel legs in the format ORIG1-DEST1[:ORIG2-DEST2...:ORIGn-DESTn], for<br>example, SFO-JFK:JFK-LHR:LHR-CDG. For airport codes, see the IATA Airline and Airport Code Search.<br>Note In your request, send either the complete route or the individual legs (_leg#_orig and _leg#_dest). If you<br>send all the fields, the value of _complete_route takes precedence over that of the _leg# fields.<br><br>**Constraints**: *Maximum Length*: `255` |
| `DepartureTime` | `string` | Optional | Departure date and time of the first leg of the trip. Use one of the following formats:<br><br>- yyyy-MM-dd HH:mm z<br>- yyyy-MM-dd hh:mm a z<br>- yyyy-MM-dd hh:mma z<br>  HH = hour in 24-hour format<br>  hh = hour in 12-hour format<br>  a = am or pm (case insensitive)<br>  z = time zone of the departing flight, for example: If the<br>  airline is based in city A, but the flight departs from city<br>  B, z is the time zone of city B at the time of departure.<br>  Important For travel information, use GMT instead of UTC, or use the local time zone.<br>  Examples<br>  2011-03-20 11:30 PM PDT<br>  2011-03-20 11:30pm GMT<br>  2011-03-20 11:30pm GMT-05:00<br>  Eastern Standard Time: GMT-05:00 or EST<br>  Note When specifying an offset from GMT, the format must be exactly as specified in the example. Insert no<br>  spaces between the time zone and the offset.<br><br>**Constraints**: *Maximum Length*: `25` |
| `JourneyType` | `string` | Optional | Type of travel, for example one way or round trip.<br><br>**Constraints**: *Maximum Length*: `32` |
| `Legs` | [`List<Leg5>`](../../doc/models/leg-5.md) | Optional | - |
| `NumberOfPassengers` | `int?` | Optional | Number of passengers for whom the ticket was issued.<br>If you do not include this field in your request, CyberSource uses a default value of 1.<br>Required for American Express SafeKey (U.S.) for travel-related requests. |
| `Passengers` | [`List<Passenger3>`](../../doc/models/passenger-3.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

TravelInformation9 travelInformation9 = new TravelInformation9
{
    ActualFinalDestination = "actualFinalDestination0",
    CompleteRoute = "completeRoute4",
    DepartureTime = "departureTime6",
    JourneyType = "journeyType8",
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
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

