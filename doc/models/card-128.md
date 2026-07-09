
# Card 128

The masked number (PAN), expirationMonth, expirationYear and type of the card used during transaction.

*This model accepts additional fields of type object.*

## Structure

`Card128`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | The masked customer’s payment card number, also known as the Primary Account Number (PAN).<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` |
| `ExpirationMonth` | `string` | Optional | Two-digit month in which the payment card expires.<br><br>Format: `MM`.<br><br>Possible Values: `01` through `12`.<br><br>**Constraints**: *Maximum Length*: `2` |
| `ExpirationYear` | `string` | Optional | Four-digit year in which the credit card expires.<br><br>Format: `YYYY`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `Type` | `string` | Optional | Value that indicates the card type. Possible Values v2 : v1:<br><br>* 001 : visa<br>* 002 : mastercard - Eurocard—European regional brand of Mastercard<br>* 003 : american express<br>* 004 : discover<br>* 005 : diners club<br>* 006 : carte blanche<br>* 007 : jcb<br>* 008 : optima<br>* 011 : twinpay credit<br>* 012 : twinpay debit<br>* 013 : walmart<br>* 014 : enRoute<br>* 015 : lowes consumer<br>* 016 : home depot consumer<br>* 017 : mbna<br>* 018 : dicks sportswear<br>* 019 : casual corner<br>* 020 : sears<br>* 021 : jal<br>* 023 : disney<br>* 024 : maestro uk domestic<br>* 025 : sams club consumer<br>* 026 : sams club business<br>* 028 : bill me later<br>* 029 : bebe<br>* 030 : restoration hardware<br>* 031 : delta online — use this value only for Ingenico ePayments. For other processors, use 001 for all Visa card types.<br>* 032 : solo<br>* 033 : visa electron<br>* 034 : dankort<br>* 035 : laser<br>* 036 : carte bleue — formerly Cartes Bancaires<br>* 037 : carta si<br>* 038 : pinless debit<br>* 039 : encoded account<br>* 040 : uatp<br>* 041 : household<br>* 042 : maestro international<br>* 043 : ge money uk<br>* 044 : korean cards<br>* 045 : style<br>* 046 : jcrew<br>* 047 : payease china processing ewallet<br>* 048 : payease china processing bank transfer<br>* 049 : meijer private label<br>* 050 : hipercard — supported only by the Comercio Latino processor.<br>* 051 : aura — supported only by the Comercio Latino processor.<br>* 052 : redecard<br>* 054 : elo — supported only by the Comercio Latino processor.<br>* 055 : capital one private label<br>* 056 : synchrony private label<br>* 057 : costco private label<br>* 060 : mada<br>* 062 : china union pay<br>* 063 : falabella private label |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card128 card128 = new Card128
{
    Number = "number0",
    ExpirationMonth = "expirationMonth8",
    ExpirationYear = "expirationYear6",
    Type = "type2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

