
# Payout Information

*This model accepts additional fields of type object.*

## Structure

`PayoutInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PushFunds` | [`PushFunds`](../../doc/models/push-funds.md) | Optional | - |
| `PullFunds` | [`PullFunds`](../../doc/models/pull-funds.md) | Optional | - |
| `GeoRestrictionIndicator` | `string` | Optional | This field indicates if the recipient issuer can accept transactions from the originator country.<br>Possible values:<br><br>- `Y`<br>- `N`<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PayoutInformation payoutInformation = new PayoutInformation
{
    PushFunds = new PushFunds
    {
        MoneyTransferFastFundsCrossBorder = "moneyTransferFastFundsCrossBorder8",
        MoneyTransferFastFundsDomestic = "moneyTransferFastFundsDomestic2",
        MoneyTransferCrossBorder = "moneyTransferCrossBorder4",
        MoneyTransferDomestic = "moneyTransferDomestic2",
        NonMoneyTransferFastFundsCrossBorder = "nonMoneyTransferFastFundsCrossBorder0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PullFunds = new PullFunds
    {
        DomesticParticipant = "domesticParticipant6",
        CrossBorderParticipant = "crossBorderParticipant6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    GeoRestrictionIndicator = "geoRestrictionIndicator6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

