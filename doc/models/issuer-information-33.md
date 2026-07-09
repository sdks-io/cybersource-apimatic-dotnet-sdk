
# Issuer Information 33

*This model accepts additional fields of type object.*

## Structure

`IssuerInformation33`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OctDomesticParticipantIndicator` | `bool?` | Optional | Domestic indicator for Push funds (OCT). If no Funds Transfer Attributes Inquiry data is available<br>for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctCrossBorderParticipantIndicator` | `bool?` | Optional | Cross-border indicator for push funds (OCT). If no Funds Transfer Attributes Inquiry data is available<br>for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctMoneyTransferDomesticIndicator` | `bool?` | Optional | Indicates whether domestic money transfer OCTs (push funds) are allowed. If no Funds Transfer Attributes<br>Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctMoneyTransferCrossBorderIndicator` | `bool?` | Optional | Indicates whether cross-border money transfer OCTs (push funds) are allowed. If no Funds Transfer Attributes<br>Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctMoneyTransferFastFundsDomesticIndicator` | `bool?` | Optional | Indicates whether domestic money transfer OCTs (fast push funds) are allowed. If no Funds Transfer Attributes<br>Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctMoneyTransferFastFundsCrossBorderIndicator` | `bool?` | Optional | Indicates whether cross-border money transfer OCTs (fast push funds) are allowed. If no Funds Transfer Attributes<br>Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctMoneyTransferMerchantCountryRestricted` | `bool?` | Optional | This field indicates if the recipient issuer can accept push funds (OCT) transactions from the merchant country.<br>If no Funds Transfer Attributes Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctNonMoneyTransferDomesticIndicator` | `bool?` | Optional | Indicates whether domestic non-money transfer OCTs (push funds) are allowed. If no Funds Transfer Attributes<br>Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctNonMoneyTransferCrossBorderIndicator` | `bool?` | Optional | Indicates whether cross-border non-money transfer OCTs (push funds) are allowed. If no Funds Transfer Attributes<br>Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctNonMoneyTransferFastFundsDomesticIndicator` | `bool?` | Optional | Indicates whether domestic non-money transfer OCTs (fast push funds) are allowed. If no Funds Transfer Attributes<br>Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctNonMoneyTransferFastFundsCrossBorderIndicator` | `bool?` | Optional | Indicates whether cross-border non-money transfer OCTs (fast push funds) are allowed. If no Funds Transfer<br>Attributes Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctOnlineGamblingDomesticIndicator` | `bool?` | Optional | Indicates whether domestic gambling OCTs (push funds) are allowed. If no Funds Transfer Attributes Inquiry<br>data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctOnlineGamblingCrossBorderIndicator` | `bool?` | Optional | Indicates whether cross-border gambling OCTs (push funds) are allowed. If no Funds Transfer Attributes Inquiry<br>data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctOnlineGamblingFastFundsDomesticIndicator` | `bool?` | Optional | Indicates whether domestic gambling OCTs (fast push funds) are allowed. If no Funds Transfer Attributes Inquiry<br>data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `OctOnlineGamblingFastFundsCrossBorderIndicator` | `bool?` | Optional | Indicates whether cross-border gambling OCTs (fast push funds) are allowed. If no Funds Transfer Attributes<br>Inquiry data is available for this card account, the field is omitted.<br><br>Supported for Visa Direct. |
| `ServiceProcessingType` | `string` | Optional | This field contains values that identify the service type under which the transaction should be processed.<br>The valid value for the Visa Alias Directory Service is A0 (Alias) and 00 (normal transaction).<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IssuerInformation33 issuerInformation33 = new IssuerInformation33
{
    OctDomesticParticipantIndicator = false,
    OctCrossBorderParticipantIndicator = false,
    OctMoneyTransferDomesticIndicator = false,
    OctMoneyTransferCrossBorderIndicator = false,
    OctMoneyTransferFastFundsDomesticIndicator = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

