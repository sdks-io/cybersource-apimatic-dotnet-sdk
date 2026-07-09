
# Ship to 7

*This model accepts additional fields of type object.*

## Structure

`ShipTo7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | First name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address1` | `string` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Address2` | `string` | Optional | Second line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Locality` | `string` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `40` |
| `AdministrativeArea` | `string` | Optional | State or province of the shipping address. Use the [State, Province, and Territory Codes for the United States and Canada](https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf) (maximum length: 2)<br><br>**Constraints**: *Maximum Length*: `40` |
| `PostalCode` | `string` | Optional | Postal code for the shipping address. The postal code must consist of 5 to 9 digits.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Country` | `string` | Optional | Country of the shipping address. Use the two-character [ISO Standard Country Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf)<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShipTo7 shipTo7 = new ShipTo7
{
    FirstName = "firstName0",
    LastName = "lastName8",
    Address1 = "address12",
    Address2 = "address26",
    Locality = "locality4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

