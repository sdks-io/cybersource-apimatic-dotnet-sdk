
# Return Address

*This model accepts additional fields of type object.*

## Structure

`ReturnAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `City` | `string` | Optional | City where the auto was returned to the rental agency.<br><br>**Constraints**: *Maximum Length*: `25` |
| `State` | `string` | Optional | State in which the auto was returned to the rental agency. Use the [State, Province, and Territory Codes for the United States and Canada](https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf).<br><br>For authorizations, this field is supported for Visa, MasterCard, and American Express.<br><br>For captures, this field is supported only for MasterCard and American Express.<br><br>**Constraints**: *Maximum Length*: `3` |
| `Country` | `string` | Optional | Country where the auto was returned to the rental agency. Use the [ISO Standard Country Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf).<br><br>**Constraints**: *Maximum Length*: `3` |
| `LocationId` | `string` | Optional | Code, address, phone number, etc. used to identify the location of the auto rental return.<br>This field is supported only for MasterCard and American Express.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Address1` | `string` | Optional | When merchant wants to send the rental address's street address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `PostalCode` | `string` | Optional | When merchant wants to send the return address's postal code.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Location` | `string` | Optional | This field contains the location where the taxi passenger was dropped off or where the auto rental vehicle was returned.<br><br>**Constraints**: *Maximum Length*: `38` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ReturnAddress returnAddress = new ReturnAddress
{
    City = "city0",
    State = "state4",
    Country = "country4",
    LocationId = "locationId2",
    Address1 = "address12",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

