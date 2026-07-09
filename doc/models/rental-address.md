
# Rental Address

*This model accepts additional fields of type object.*

## Structure

`RentalAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `City` | `string` | Optional | City in which the auto was rented.<br><br>For authorizations, this field is supported for Visa, MasterCard, and American Express.<br><br>For captures, this field is supported only for American Express.<br><br>For all other card types, this field is ignored.<br><br>**Constraints**: *Maximum Length*: `25` |
| `State` | `string` | Optional | State in which the auto was rented. Use the [State, Province, and Territory Codes for the United States and Canada](https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf).<br><br>**Constraints**: *Maximum Length*: `3` |
| `Country` | `string` | Optional | Country where the auto was rented. Use the [ISO Standard Country Codes.](https://developer.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf)<br>This field is supported only for American Express.<br><br>**Constraints**: *Maximum Length*: `3` |
| `LocationId` | `string` | Optional | The agency code, address, phone number, etc., used to identify the location where the vehicle was rented.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Address1` | `string` | Optional | Address from where the vehicle was rented.<br><br>**Constraints**: *Maximum Length*: `13` |
| `Address2` | `string` | Optional | Address from where the vehicle was rented.<br><br>**Constraints**: *Maximum Length*: `13` |
| `PostalCode` | `string` | Optional | When merchant wants to send the rental address's postal code.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Location` | `string` | Optional | This field contains the location where a taxi passenger was picked up or where an auto rental vehicle was picked up. In most cases, this is the rental agency's business name that appears on the storefront and/or customer receipts, commonly referred to as the DBA (Doing Business As) name. However, if the vehicle was picked up at another location (e.g., a hotel,auto dealership, repair shop, etc.), the name of that location should be used. This entry must be easily recognized by the Cardmember to avoid unnecessary inquiries. If the name is more than 38  characters, use proper and meaningful abbreviation, when possible.<br><br>**Constraints**: *Maximum Length*: `38` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RentalAddress rentalAddress = new RentalAddress
{
    City = "city6",
    State = "state0",
    Country = "country8",
    LocationId = "locationId6",
    Address1 = "address12",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

