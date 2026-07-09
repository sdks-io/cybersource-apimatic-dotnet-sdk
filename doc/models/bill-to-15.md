
# Bill to 15

*This model accepts additional fields of type object.*

## Structure

`BillTo15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | Customer’s first name. This name must be the same as the name on the card.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Customer’s last name. This name must be the same as the name on the card.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Company` | `string` | Optional | Name of the customer’s company.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address1` | `string` | Optional | Payment card billing street address as it appears on the credit card issuer’s records.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | Additional address information.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Locality` | `string` | Optional | Payment card billing city.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdministrativeArea` | `string` | Optional | State or province of the billing address. Use the State, Province, and Territory Codes for the United States<br>and Canada.<br><br>**Constraints**: *Maximum Length*: `20` |
| `PostalCode` | `string` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br><br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br><br>**Example** `12345-6789`<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br><br>**Example** `A1B 2C3`<br><br>**Constraints**: *Maximum Length*: `10` |
| `Country` | `string` | Optional | Payment card billing country. Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Email` | `string` | Optional | Customer's email address, including the full domain name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `PhoneNumber` | `string` | Optional | Customer’s phone number.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillTo15 billTo15 = new BillTo15
{
    FirstName = "firstName8",
    LastName = "lastName0",
    Company = "company4",
    Address1 = "address14",
    Address2 = "address28",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

