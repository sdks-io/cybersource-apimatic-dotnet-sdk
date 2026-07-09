
# Address

Contains address information related to the order

*This model accepts additional fields of type object.*

## Structure

`Address`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address1` | `string` | Optional | First line of the street address<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | Second line of the street address<br><br>**Constraints**: *Maximum Length*: `60` |
| `Locality` | `string` | Optional | City of the street address.<br>Required when adding the address to a list.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Country` | `string` | Optional | Country of the street address. Use the two-character codes located in the Support Center.<br>Required if address1 is present.<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdministrativeArea` | `string` | Optional | State, province, or territory of the street address. Use the two-character codes located in the Support Center.<br><br>**Constraints**: *Maximum Length*: `2` |
| `PostalCode` | `string` | Optional | Postal code of the street address. Required when adding the address to a list.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Address address = new Address
{
    Address1 = "address14",
    Address2 = "address28",
    Locality = "locality6",
    Country = "country0",
    AdministrativeArea = "administrativeArea2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

