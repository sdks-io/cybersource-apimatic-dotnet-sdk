
# Standard Address

*This model accepts additional fields of type object.*

## Structure

`StandardAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address1` | [`Address1`](../../doc/models/address-1.md) | Optional | - |
| `Address2` | `string` | Optional | Second line of the standardized address.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Address3` | `string` | Optional | Third line of the standardized address.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Address4` | `string` | Optional | Fourth line of the standardized address.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Locality` | `string` | Optional | Standardized city name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `County` | `string` | Optional | U.S. county if available.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Country` | `string` | Optional | Standardized country name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Csz` | `string` | Optional | Standardized city, state or province, and ZIP +4 code or postal code line.<br><br>**Constraints**: *Maximum Length*: `255` |
| `IsoCountry` | `string` | Optional | Standardized two-character ISO country code.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdministrativeArea` | `string` | Optional | U.S.P.S. standardized state or province abbreviation.<br><br>**Constraints**: *Maximum Length*: `255` |
| `PostalCode` | `string` | Optional | Standardized U.S. ZIP + 4 postal code.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

StandardAddress standardAddress = new StandardAddress
{
    Address1 = new Address1
    {
        WithApartment = "withApartment0",
        WithoutApartment = "withoutApartment6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Address2 = "address20",
    Address3 = "address38",
    Address4 = "address42",
    Locality = "locality8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

