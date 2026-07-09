
# Company

*This model accepts additional fields of type object.*

## Structure

`Company`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the customer’s company.<br><br>**CyberSource through VisaNet**<br>Credit card networks cannot process transactions that contain non-ASCII characters. CyberSource through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent CyberSource through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, CyberSource through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address1` | `string` | Optional | First line in the street address of the company purchasing the product.<br><br>**Constraints**: *Maximum Length*: `40` |
| `Address2` | `string` | Optional | Additional address information for the company purchasing the product.<br><br>**Constraints**: *Maximum Length*: `40` |
| `Locality` | `string` | Optional | City in the address of the company purchasing the product.<br><br>**Constraints**: *Maximum Length*: `30` |
| `AdministrativeArea` | `string` | Optional | State or province in the address of the company purchasing the product. Use the State, Province, and Territory<br>Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `50` |
| `PostalCode` | `string` | Optional | Postal code in the address of the company purchasing the product. The postal code must consist of 5 to 9 digits.<br><br>When the company country is the U.S., the 9-digit postal code must follow this format:<br>**[5 digits][dash][4 digits]**<br><br>#### Example<br><br>`12345-6789`<br><br>When the company country is Canada, the 6-digit postal code must follow this format:<br>**[alpha][numeric][alpha][space][numeric][alpha][numeric]**<br><br>#### Example<br><br>`A1B 2C3`<br><br>**Constraints**: *Maximum Length*: `10` |
| `Country` | `string` | Optional | Country in the address of the company purchasing the product. Use the [ISO Standard Country Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf).<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Company company = new Company
{
    Name = "name0",
    Address1 = "address18",
    Address2 = "address22",
    Locality = "locality0",
    AdministrativeArea = "administrativeArea6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

