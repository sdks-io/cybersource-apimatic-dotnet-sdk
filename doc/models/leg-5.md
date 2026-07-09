
# Leg 5

*This model accepts additional fields of type object.*

## Structure

`Leg5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Origination` | `string` | Optional | Use to specify the airport code for the origin of the leg of the trip, which is designated by the pound (#)<br>symbol in the field name. This code is usually three digits long, for example: SFO = San Francisco.<br>Do not use the colon (:) or the dash (-). For airport codes, see the IATA Airline and Airport Code Search.<br>The leg number can be a positive integer from 0 to N.<br>For example:<br>`travelInformation.legs.0.origination=SFO`<br>`travelInformation.legs.1.origination=SFO`<br><br>**Note** In your request, send either the complete route or the individual legs (`legs.0.origination` and `legs.n.destination`). If you<br>send all the fields, the complete route takes precedence over the individual legs.<br><br>For details, see the `decision_manager_travel_leg#_orig` field description in _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `3` |
| `Destination` | `string` | Optional | Use to specify the airport code for the destination of the leg of the trip, which is designated by the pound (#)<br>symbol in the field name. This code is usually three digits long, for example: SFO = San Francisco. Do not use the<br>colon (:) or the dash (-). For airport codes, see [IATA Airline and Airport Code Search](https://www.iata.org/publications/Pages/code-search.aspx). The leg number can be a<br>positive integer from 0 to N.<br>For example:<br><br>`travelInformation.legs.0.destination=SFO`<br>`travelInformation.legs.1.destination=SFO`<br><br>**Note** In your request, send either the complete route or the individual legs (`legs.0.origination` and `legs.n.destination`). If you<br>send all the fields, the complete route takes precedence over the individual legs.<br><br>For details, see the `decision_manager_travel_leg#_dest` field description in _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `3` |
| `CarrierCode` | `string` | Optional | International Air Transport Association (IATA) code for the carrier for this leg of the trip.<br>Required for each leg.<br>Required for American Express SafeKey (U.S.) for travel-related requests.<br><br>**Constraints**: *Maximum Length*: `2` |
| `DepartureDate` | `string` | Optional | Departure date for the first leg of the trip. Format: YYYYMMDD.<br>Required for American Express SafeKey (U.S.) for travel-related requests. |
| `DepartureTime` | `int?` | Optional | Time of departure for this leg of the trip. The format is military time and HHMM:<br>If not all zeros, then the hours must be `00-23` and the minutes must be `00-59`.<br>Format: English characters only.<br>Optional request field for travel legs. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Leg5 leg5 = new Leg5
{
    Origination = "origination8",
    Destination = "destination0",
    CarrierCode = "carrierCode0",
    DepartureDate = "departureDate2",
    DepartureTime = 222,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

