
# Service Location

*This model accepts additional fields of type object.*

## Structure

`ServiceLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Locality` | `string` | Optional | #### Visa Platform Connect<br><br>Merchant’s service location city name. When merchant provides services from a location other than the location identified as merchant location.<br><br>**Constraints**: *Maximum Length*: `20` |
| `CountrySubdivisionCode` | `string` | Optional | #### Visa Platform Connect<br><br>Merchant’s service location country subdivision code. When merchant provides services from a location other than the location identified as merchant location.<br><br>**Constraints**: *Maximum Length*: `9` |
| `CountryCode` | `string` | Optional | #### Visa Platform Connect<br><br>Merchant’s service location country code. When merchant provides services from a location other than the location identified as merchant location.<br><br>**Constraints**: *Maximum Length*: `3` |
| `PostalCode` | `string` | Optional | #### Visa Platform Connect<br><br>Merchant’s service location postal code. When merchant provides services from a location other than the location identified as merchant location.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ServiceLocation serviceLocation = new ServiceLocation
{
    Locality = "locality2",
    CountrySubdivisionCode = "countrySubdivisionCode6",
    CountryCode = "countryCode6",
    PostalCode = "postalCode0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

