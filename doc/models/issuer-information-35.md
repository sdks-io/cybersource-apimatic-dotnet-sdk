
# Issuer Information 35

*This model accepts additional fields of type object.*

## Structure

`IssuerInformation35`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | This field contains the issuer name.<br><br>**Constraints**: *Maximum Length*: `200` |
| `Country` | `string` | Optional | This field contains [2-character ISO Country Codes](http://apps.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf) for the issuer.<br><br>**Constraints**: *Maximum Length*: `2` |
| `BinLength` | `string` | Optional | This field contains the length of the BIN.<br><br>**Constraints**: *Maximum Length*: `2` |
| `PhoneNumber` | `string` | Optional | This field contains the customer service phone number for the issuer.<br><br>**Constraints**: *Maximum Length*: `50` |
| `TransactionInformation` | `string` | Optional | In a Mastercard Transaction, this field contains the unique identifier (Transaction Link ID) for the first transaction in a transaction life cycle.<br>This ID is crucial for maintaining continuity and linking subsequent operations to the original transaction.<br><br>**Constraints**: *Maximum Length*: `36` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IssuerInformation35 issuerInformation35 = new IssuerInformation35
{
    Name = "name2",
    Country = "country6",
    BinLength = "binLength2",
    PhoneNumber = "phoneNumber8",
    TransactionInformation = "transactionInformation0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

