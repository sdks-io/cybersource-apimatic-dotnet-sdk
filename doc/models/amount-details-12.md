
# Amount Details 12

*This model accepts additional fields of type object.*

## Structure

`AmountDetails12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CashbackAmount` | `string` | Optional | This field contains the purchase cashback amount expressed in the acquirer transaction currency.<br>Use this field only for clearing with your acquirer.<br><br>**Constraints**: *Maximum Length*: `12` |
| `SettlementAmount` | `string` | Optional | This is a multicurrency field. It contains the transaction amount (field 4), converted to the Currency used to bill the cardholder’s account.<br>This field is returned for OCT transactions.<br><br>**Constraints**: *Maximum Length*: `12` |
| `SettlementCurrency` | `string` | Optional | This is a multicurrency-only field. It contains a 3-digit numeric code that identifies the currency used by the issuer to bill the cardholder's account.<br>This field is returned for OCT transactions.<br><br>**Constraints**: *Maximum Length*: `3` |
| `ExchangeRate` | `string` | Optional | Exchange rate returned by the DCC service. Includes a decimal point and a maximum of 4 decimal places.<br><br>**Constraints**: *Maximum Length*: `13` |
| `ForeignAmount` | `string` | Optional | Set this field to the converted amount that was returned by the DCC provider.<br><br>**Constraints**: *Maximum Length*: `15` |
| `ForeignCurrency` | `string` | Optional | Set this field to the converted amount that was returned by the DCC provider.<br><br>**Constraints**: *Maximum Length*: `5` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails12 amountDetails12 = new AmountDetails12
{
    CashbackAmount = "cashbackAmount0",
    SettlementAmount = "settlementAmount4",
    SettlementCurrency = "settlementCurrency4",
    ExchangeRate = "exchangeRate2",
    ForeignAmount = "foreignAmount4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

