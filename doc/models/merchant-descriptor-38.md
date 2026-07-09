
# Merchant Descriptor 38

*This model accepts additional fields of type object.*

## Structure

`MerchantDescriptor38`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address1` | `string` | Optional | First line of merchant's address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdministrativeArea` | `string` | Optional | The state where the merchant is located.<br><br>**Constraints**: *Maximum Length*: `6` |
| `Contact` | `string` | Optional | Contact information for the merchant. This field contains additional information for contacting the merchant, such as an additional phone number or a contact name.<br><br>**Constraints**: *Maximum Length*: `14` |
| `Country` | `string` | Optional | Merchant's country.<br><br>**Constraints**: *Maximum Length*: `2` |
| `County` | `string` | Optional | Merchant's county. Used for US Merchants only.  Send a 3-digit numeric FIPS county code. https://www2.census.gov/programs-surveys/decennial/2010/partners/pdf/FIPS_StateCounty_Code.pdf<br><br>**Constraints**: *Maximum Length*: `3` |
| `CustomerServicePhoneNumber` | `string` | Optional | Indicates customer service phone number of Merchant.<br><br>**Constraints**: *Maximum Length*: `27` |
| `Locality` | `string` | Optional | Merchant's City.<br><br>**Constraints**: *Maximum Length*: `30` |
| `Name` | `string` | Optional | Merchant's name.<br><br>**Constraints**: *Maximum Length*: `25` |
| `Phone` | `string` | Optional | Merchant's phone.<br><br>**Constraints**: *Maximum Length*: `13` |
| `PostalCode` | `string` | Optional | Merchant's postal code.<br><br>**Constraints**: *Maximum Length*: `14` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDescriptor38 merchantDescriptor38 = new MerchantDescriptor38
{
    Address1 = "address12",
    AdministrativeArea = "administrativeArea6",
    Contact = "contact2",
    Country = "country4",
    County = "county6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

