
# Ship to 8

*This model accepts additional fields of type object.*

## Structure

`ShipTo8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Method` | `string` | Optional | shipping method for the product.<br>Possible values are:<br><br>- `sameday`<br>- `oneday`<br>- `twoday`<br>- `threeday`<br>- `lowcost`<br>- `pickup`<br>- `other`<br>- `none`<br><br>**Constraints**: *Maximum Length*: `225` |
| `FirstName` | `string` | Optional | First name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address1` | `string` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Address2` | `string` | Optional | Second line of the shipping address<br><br>**Constraints**: *Maximum Length*: `100` |
| `Locality` | `string` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `PostalCode` | `string` | Optional | Postal code of shipping address. Consists of 5 to 9 digits.<br><br>**Constraints**: *Maximum Length*: `20` |
| `AdministrativeArea` | `string` | Optional | State or province of shipping address. This is a State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `40` |
| `Country` | `string` | Optional | Country of shipping address. This is a two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `PhoneNumber` | `string` | Optional | Phone number of shipping address.<br><br>**Constraints**: *Maximum Length*: `20` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShipTo8 shipTo8 = new ShipTo8
{
    Method = "method2",
    FirstName = "firstName0",
    LastName = "lastName8",
    Address1 = "address12",
    Address2 = "address26",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

