
# Ship to 1

*This model accepts additional fields of type object.*

## Structure

`ShipTo1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Firstname` | `string` | Optional | First name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Lastname` | `string` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address1` | `string` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Address2` | `string` | Optional | Second line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Locality` | `string` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdministrativeArea` | `string` | Optional | State or province of shipping address. This is a State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `40` |
| `PostalCode` | `string` | Optional | Postal code of the shipping address. Consists of 5 to 9 digits.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Country` | `string` | Optional | Country of shipping address. This is a two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `PhoneNumber` | `string` | Optional | Phone number of the recipient.<br><br>**Constraints**: *Maximum Length*: `20` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShipTo1 shipTo1 = new ShipTo1
{
    Firstname = "firstname0",
    Lastname = "lastname6",
    Address1 = "address10",
    Address2 = "address24",
    Locality = "locality2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

