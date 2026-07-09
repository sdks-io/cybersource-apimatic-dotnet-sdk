
# Push Funds

*This model accepts additional fields of type object.*

## Structure

`PushFunds`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MoneyTransferFastFundsCrossBorder` | `string` | Optional | This field indicates if cross-border money transfer OCTs (fast push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `MoneyTransferFastFundsDomestic` | `string` | Optional | This field indicates if domestic money transfer OCTs (fast push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `MoneyTransferCrossBorder` | `string` | Optional | This field indicates if cross-border money transfer OCTs (push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `MoneyTransferDomestic` | `string` | Optional | This field indicates if domestic money transfer OCTs (push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `NonMoneyTransferFastFundsCrossBorder` | `string` | Optional | This field indicates if cross-border non-money transfer OCTs (fast push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `NonMoneyTransferFastFundsDomestic` | `string` | Optional | This field indicates if domestic non-money transfer OCTs (fast push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `NonMoneyTransferCrossBorder` | `string` | Optional | This field indicates if cross-border non-money transfer OCTs (push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `NonMoneyTransferDomestic` | `string` | Optional | This field indicates if domestic non-money transfer OCTs (push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `OnlineGamblingFastFundsCrossBorder` | `string` | Optional | This field indicates if cross-border gambling OCTs (fast push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `OnlineGamblingFastFundsDomestic` | `string` | Optional | This field indicates if domestic gambling OCTs (fast push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `OnlineGamblingCrossBorder` | `string` | Optional | This field indicates if cross-border gambling OCTs (push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `OnlineGamblingDomestic` | `string` | Optional | This field indicates if domestic gambling OCTs (push funds) are allowed.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `DomesticParticipant` | `string` | Optional | This field indicates if domestic OCTs (push funds) are allowed.<br>Possible values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `CrossBorderParticipant` | `string` | Optional | This field indicates if cross-border OCTs (push funds) are allowed.<br>Possible values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PushFunds pushFunds = new PushFunds
{
    MoneyTransferFastFundsCrossBorder = "moneyTransferFastFundsCrossBorder8",
    MoneyTransferFastFundsDomestic = "moneyTransferFastFundsDomestic2",
    MoneyTransferCrossBorder = "moneyTransferCrossBorder4",
    MoneyTransferDomestic = "moneyTransferDomestic2",
    NonMoneyTransferFastFundsCrossBorder = "nonMoneyTransferFastFundsCrossBorder0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

