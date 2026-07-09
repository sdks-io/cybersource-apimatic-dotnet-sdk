
# Passenger

Contains travel-related passenger details used by DM service only.

*This model accepts additional fields of type object.*

## Structure

`Passenger`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Passenger classification associated with the price of the ticket. You can use one of the following values:<br><br>- `ADT`: Adult<br>- `CNN`: Child<br>- `INF`: Infant<br>- `YTH`: Youth<br>- `STU`: Student<br>- `SCR`: Senior Citizen<br>- `MIL`: Military<br><br>**Constraints**: *Maximum Length*: `32` |
| `Status` | `string` | Optional | Your company's passenger classification, such as with a frequent flyer program. In this case, you might use<br>values such as `standard`, `gold`, or `platinum`.<br><br>**Constraints**: *Maximum Length*: `32` |
| `Phone` | `string` | Optional | Passenger's phone number. If the order is from outside the U.S., CyberSource recommends that you include<br>the [ISO Standard Country Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf).<br><br>**Constraints**: *Maximum Length*: `15` |
| `FirstName` | `string` | Optional | Passenger's first name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Passenger's last name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Id` | `string` | Optional | ID of the passenger to whom the ticket was issued. For example, you can use this field for the frequent flyer<br>number.<br><br>**Constraints**: *Maximum Length*: `40` |
| `Email` | `string` | Optional | Passenger's email address, including the full domain name, such as jdoe@example.com.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Nationality` | `string` | Optional | Passenger's nationality country. Use the two character [ISO Standard Country Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf).<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Passenger passenger = new Passenger
{
    Type = "type0",
    Status = "status2",
    Phone = "phone0",
    FirstName = "firstName6",
    LastName = "lastName4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

