
# Travel Information 3

*This model accepts additional fields of type object.*

## Structure

`TravelInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Duration` | `string` | Optional | Duration of the auto rental or lodging rental.<br><br>#### Auto rental<br><br>This field is supported for Visa, MasterCard, and American Express.<br>**Important** If this field is not included when the `processingInformation.industryDataType` is auto rental,<br>the transaction is declined.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Agency` | [`Agency`](../../doc/models/agency.md) | Optional | - |
| `AutoRental` | [`AutoRental`](../../doc/models/auto-rental.md) | Optional | - |
| `Lodging` | [`Lodging`](../../doc/models/lodging.md) | Optional | - |
| `Transit` | [`Transit2`](../../doc/models/transit-2.md) | Optional | - |
| `VehicleData` | [`VehicleData`](../../doc/models/vehicle-data.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

TravelInformation3 travelInformation3 = new TravelInformation3
{
    Duration = "duration4",
    Agency = new Agency
    {
        Code = "code4",
        Name = "name6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AutoRental = new AutoRental
    {
        NoShowIndicator = false,
        CustomerName = "customerName0",
        VehicleClass = "vehicleClass4",
        DistanceTravelled = "distanceTravelled6",
        DistanceUnit = "distanceUnit0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Lodging = new Lodging
    {
        CheckInDate = "checkInDate0",
        CheckOutDate = "checkOutDate2",
        Room = new List<Room>
        {
            new Room
            {
                DailyRate = "dailyRate0",
                NumberOfNights = 138,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Room
            {
                DailyRate = "dailyRate0",
                NumberOfNights = 138,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        SmokingPreference = "smokingPreference2",
        NumberOfRooms = 16,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Transit = new Transit2
    {
        Airline = new Airline2
        {
            IsDomestic = "isDomestic8",
            BookingReferenceNumber = "bookingReferenceNumber6",
            CarrierName = "carrierName0",
            TicketIssuer = new TicketIssuer
            {
                Code = "code2",
                Name = "name4",
                Address = "address0",
                Locality = "locality6",
                AdministrativeArea = "administrativeArea0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            TicketNumber = "ticketNumber4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

