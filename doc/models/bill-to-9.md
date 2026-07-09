
# Bill to 9

*This model accepts additional fields of type object.*

## Structure

`BillTo9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | Customer’s first name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Customer’s last name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address1` | `string` | Optional | First line of the billing street address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | Additional address information.<br>Example: Attention - Accounts Payable<br><br>**Constraints**: *Maximum Length*: `60` |
| `Locality` | `string` | Optional | City of the billing address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdministrativeArea` | `string` | Optional | State of the billing address in the U.S.<br><br>**Constraints**: *Maximum Length*: `2` |
| `PostalCode` | `string` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br>A 9-digit postal code must follow this format: [5 digits][dash][4 digits]<br><br>Example: 12345-6789"<br><br>**Constraints**: *Maximum Length*: `10` |
| `Country` | `string` | Optional | Billing country. Use the two character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Email` | `string` | Optional | Customer’s email address, including the full<br>domain name.<br><br>**Constraints**: *Maximum Length*: `256` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillTo9 billTo9 = new BillTo9
{
    FirstName = "firstName2",
    LastName = "lastName6",
    Address1 = "address10",
    Address2 = "address24",
    Locality = "locality2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

