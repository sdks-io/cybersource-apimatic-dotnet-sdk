
# Ship to 14

*This model accepts additional fields of type object.*

## Structure

`ShipTo14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | First name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Company` | `string` | Optional | Company associated with the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address1` | `string` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | Second line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Locality` | `string` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdministrativeArea` | `string` | Optional | State or province of the shipping address. Use 2 character the State,<br>Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `20` |
| `PostalCode` | `string` | Optional | Postal code for the shipping address. The postal code must consist of 5 to 9 digits.<br><br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br><br>Example 12345-6789<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br><br>Example A1B 2C3<br><br>**American Express Direct**\<br>Before sending the postal code to the processor, all nonalphanumeric characters are removed and, if the<br>remaining value is longer than nine characters, truncates the value starting from the right side.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Country` | `string` | Optional | Country of the shipping address. Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Email` | `string` | Optional | Email associated with the shipping address.<br><br>**Constraints**: *Maximum Length*: `320` |
| `PhoneNumber` | `string` | Optional | Phone number associated with the shipping address.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShipTo14 shipTo14 = new ShipTo14
{
    FirstName = "firstName2",
    LastName = "lastName6",
    Company = "company2",
    Address1 = "address10",
    Address2 = "address24",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

