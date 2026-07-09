
# Lodging

*This model accepts additional fields of type object.*

## Structure

`Lodging`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CheckInDate` | `string` | Optional | Date on which the guest checked in. In the case of a no-show or a reservation, the scheduled arrival date.<br>Format: `MMDDYY`. For best interchange rates, make sure it is a valid date.<br><br>**Constraints**: *Maximum Length*: `6` |
| `CheckOutDate` | `string` | Optional | Date on which the guest checked out.<br>Format: `MMDDYY`. For best interchange rates, make sure it is a valid date.<br><br>**Constraints**: *Maximum Length*: `6` |
| `Room` | [`List<Room>`](../../doc/models/room.md) | Optional | The object containing the number of nights and the daily rate that applies for that no of nights. |
| `SmokingPreference` | `string` | Optional | Smoking preference of the guest.<br>Possible values:<br><br>- `Y`: smoking room<br>- `N`: non-smoking room<br><br>**Constraints**: *Maximum Length*: `1` |
| `NumberOfRooms` | `int?` | Optional | Number of rooms booked by the cardholder.<br><br>**Constraints**: `>= 1`, `<= 99` |
| `NumberOfGuests` | `int?` | Optional | Number of guests staying in the room.<br><br>**Constraints**: `>= 1`, `<= 99` |
| `RoomBedType` | `string` | Optional | Type of room, such as queen, king, or two doubles.<br><br>**Constraints**: *Maximum Length*: `12` |
| `RoomTaxType` | `string` | Optional | Type of tax, such as tourist or hotel.<br><br>**Constraints**: *Maximum Length*: `10` |
| `RoomRateType` | `string` | Optional | Type of rate, such as corporate or senior citizen.<br><br>**Constraints**: *Maximum Length*: `12` |
| `GuestName` | `string` | Optional | Name of the guest under which the room is reserved.<br><br>**Constraints**: *Maximum Length*: `40` |
| `CustomerServicePhoneNumber` | `string` | Optional | Your toll-free customer service phone number.<br><br>**Constraints**: *Maximum Length*: `17` |
| `CorporateClientCode` | `string` | Optional | Code assigned to a business. You can use this code to identify corporate rates and discounts for guests.<br><br>**Constraints**: *Maximum Length*: `17` |
| `AdditionalDiscountAmount` | `string` | Optional | Amount of an additional coupon or discount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `RoomLocation` | `string` | Optional | Location of room, such as lake view or ocean view.<br><br>**Constraints**: *Maximum Length*: `10` |
| `SpecialProgramCode` | `string` | Optional | Code that identifies special circumstances.<br>Possible values:<br><br>- `1`: lodging (default)<br>- `2`: no show reservation<br>- `3`: advanced deposit<br><br>**Constraints**: *Maximum Length*: `1` |
| `TotalTaxAmount` | `string` | Optional | Total tax amount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `PrepaidCost` | `string` | Optional | Prepaid amount, such as a deposit.<br><br>**Constraints**: *Maximum Length*: `12` |
| `FoodAndBeverageCost` | `string` | Optional | Cost for all food and beverages.<br><br>**Constraints**: *Maximum Length*: `12` |
| `RoomTaxAmount` | `string` | Optional | Total tax for the room.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdjustmentAmount` | `string` | Optional | Adjusted amount charged in addition to the reservation amount after the stay is complete.<br><br>**Constraints**: *Maximum Length*: `12` |
| `PhoneCost` | `string` | Optional | Cost of telephone services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `RestaurantCost` | `string` | Optional | Cost of restaurant purchases<br><br>**Constraints**: *Maximum Length*: `12` |
| `RoomServiceCost` | `string` | Optional | Cost of room service.<br><br>**Constraints**: *Maximum Length*: `12` |
| `MiniBarCost` | `string` | Optional | Cost of mini-bar purchases.<br><br>**Constraints**: *Maximum Length*: `12` |
| `LaundryCost` | `string` | Optional | Cost of laundry services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `MiscellaneousCost` | `string` | Optional | Miscellaneous costs.<br><br>**Constraints**: *Maximum Length*: `12` |
| `GiftShopCost` | `string` | Optional | Cost of gift shop purchases.<br><br>**Constraints**: *Maximum Length*: `12` |
| `MovieCost` | `string` | Optional | Cost of movies.<br><br>**Constraints**: *Maximum Length*: `12` |
| `HealthClubCost` | `string` | Optional | Cost of health club services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `ValetParkingCost` | `string` | Optional | Cost of valet parking services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `CashDisbursementCost` | `string` | Optional | Cost of the cash that was disbursed plus any associated service fees<br><br>**Constraints**: *Maximum Length*: `12` |
| `NonRoomCost` | `string` | Optional | Cost of non-room purchases, such as meals and gifts.<br><br>**Constraints**: *Maximum Length*: `12` |
| `BusinessCenterCost` | `string` | Optional | Cost of business center services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `LoungeBarCost` | `string` | Optional | Cost of lounge and bar purchases.<br><br>**Constraints**: *Maximum Length*: `12` |
| `TransportationCost` | `string` | Optional | Cost of transportation services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `GratuityAmount` | `string` | Optional | Gratuity.<br><br>**Constraints**: *Maximum Length*: `12` |
| `ConferenceRoomCost` | `string` | Optional | Cost of conference room services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AudioVisualCost` | `string` | Optional | Cost of audio visual services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `BanquestCost` | `string` | Optional | Cost of banquet services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `NonRoomTaxAmount` | `string` | Optional | Tax on non-room purchases.<br><br>**Constraints**: *Maximum Length*: `12` |
| `EarlyCheckOutCost` | `string` | Optional | Service fee for early departure.<br><br>**Constraints**: *Maximum Length*: `12` |
| `InternetAccessCost` | `string` | Optional | Cost of Internet access.<br><br>**Constraints**: *Maximum Length*: `12` |
| `Name` | `string` | Optional | Name of the hotel for which the reservation is for. Mandatory in case the<br>merchant’s business type is Hotel.<br><br>**Constraints**: *Maximum Length*: `255` |
| `HotelName` | `string` | Optional | The name of the hotel for which the reservation was made. |
| `CheckInDateTime` | `string` | Optional | The date of the check-in in GMT+8 offset. |
| `CheckOutDateTime` | `string` | Optional | The date of the check-out in GMT+8 offset. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Lodging lodging = new Lodging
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
};
```

