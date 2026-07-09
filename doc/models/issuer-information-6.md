
# Issuer Information 6

*This model accepts additional fields of type object.*

## Structure

`IssuerInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | This field contains the issuer name.<br><br>**Constraints**: *Maximum Length*: `200` |
| `Country` | `string` | Optional | This field contains [2-character ISO Country Codes](http://apps.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf) for the issuer.<br><br>**Constraints**: *Maximum Length*: `2` |
| `BinLength` | `string` | Optional | This field contains the length of the BIN. In some cases, this field may be absent if we do not receive accurate information from the network source.<br><br>**Constraints**: *Maximum Length*: `2` |
| `AccountPrefix` | `string` | Optional | This field contains the first 6 to 8 digits of a primary account number (PAN). The length of the field is determined by [PCI-DSS standards for truncation](https://pcissc.secure.force.com/faq/articles/Frequently_Asked_Question/What-are-acceptable-formats-for-truncation-of-primary-account-numbers).In case the input is not the full intrument (PAN or TOKEN), this field may be truncated.<br><br>**Constraints**: *Maximum Length*: `8` |
| `PhoneNumber` | `string` | Optional | This field contains the customer service phone number for the issuer.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IssuerInformation6 issuerInformation6 = new IssuerInformation6
{
    Name = "name6",
    Country = "country0",
    BinLength = "binLength6",
    AccountPrefix = "accountPrefix8",
    PhoneNumber = "phoneNumber4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

