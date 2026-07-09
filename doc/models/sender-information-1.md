
# Sender Information 1

*This model accepts additional fields of type object.*

## Structure

`SenderInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | First name of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 35 characters including spaces.<br>* Required for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `35` |
| `LastName` | `string` | Optional | Last name of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Optional for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 35 characters including spaces.<br>* Optional for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `35` |
| `Address1` | `string` | Optional | Street address of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 50 characters including spaces.<br>* Required for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Locality` | `string` | Optional | City of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 25 characters including spaces.<br>* Required for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `25` |
| `CountryCode` | `string` | Optional | Country of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must be a valid three character ISO country code as defined by ISO 3166.<br>* Must not be greater than 3 characters.<br>* Required for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdministrativeArea` | `string` | Optional | The state or province of the sender.<br>This field is applicable for AFT transactions when the sender country is US or CA. Else it is optional.<br><br>Must be a two character value<br><br>**Constraints**: *Maximum Length*: `2` |
| `Account` | [`Account6`](../../doc/models/account-6.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SenderInformation1 senderInformation1 = new SenderInformation1
{
    FirstName = "firstName4",
    LastName = "lastName2",
    Address1 = "address16",
    Locality = "locality8",
    CountryCode = "countryCode4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

