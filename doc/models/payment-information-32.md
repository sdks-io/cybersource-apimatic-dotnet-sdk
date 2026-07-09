
# Payment Information 32

Contains response information about the payment.

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation32`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BinCountry` | `string` | Optional | Country (two-digit country code) associated with the BIN of the customer’s card used for the payment.<br>Returned if the information is available. Use this field for additional information when reviewing orders.<br>This information is also displayed in the details page of the CyberSource Business Center.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AccountType` | `string` | Optional | Type of payment card account. This field can refer to a credit card, debit card, or prepaid card<br>account type.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Issuer` | `string` | Optional | Name of the bank or entity that issued the card account.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Scheme` | `string` | Optional | Subtype of card account. This field can contain one of the following values:<br><br>- Maestro International<br>- Maestro UK Domestic<br>- MasterCard Credit<br>- MasterCard Debit<br>- Visa Credit<br>- Visa Debit<br>- Visa Electron<br><br>**Note** Additional values may be present.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Bin` | `string` | Optional | Credit card BIN (the first six digits of the credit card).Derived either from the `cc_bin` request field<br>or from the first six characters of the `customer_cc_num` field.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation32 paymentInformation32 = new PaymentInformation32
{
    BinCountry = "binCountry2",
    AccountType = "accountType6",
    Issuer = "issuer6",
    Scheme = "scheme6",
    Bin = "bin6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

