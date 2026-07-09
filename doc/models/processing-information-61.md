
# Processing Information 61

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation61`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BusinessApplicationId` | `string` | Optional | Payouts transaction type.<br><br>Applicable Processors: FDC Compass, Paymentech, CtV<br><br>Possible values:<br><br>**Credit Card Bill Payment**<br><br>- **CP**: credit card bill payment<br><br>**Funds Disbursement**<br><br>- **FD**: funds disbursement<br>- **GD**: government disbursement<br>- **MD**: merchant disbursement<br><br>**Money Transfer**<br><br>- **AA**: account to account. Sender and receiver are same person.<br>- **PP**: person to person. Sender and receiver are different.<br><br>**Prepaid Load**<br><br>- **TU**: top up<br><br>**Constraints**: *Maximum Length*: `2` |
| `NetworkRoutingOrder` | `string` | Optional | This field is optionally used by Push Payments Gateway participants (merchants and acquirers) to get the attributes for specified networks only.<br>The networks specified in this field must be a subset of the information provided during program enrollment. Refer to Sharing Group Code/Network Routing Order.<br>Note: Supported only in US for domestic transactions involving Push Payments Gateway Service.<br><br>VisaNet checks to determine if there are issuer routing preferences for any of the networks specified by the network routing order.<br>If an issuer preference exists for one of the specified debit networks, VisaNet makes a routing selection based on the issuer’s preference.<br>If an issuer preference exists for more than one of the specified debit networks, or if no issuer preference exists, VisaNet makes a selection based on the acquirer’s routing priorities.<br><br>**Constraints**: *Maximum Length*: `30` |
| `CommerceIndicator` | `string` | Optional | Type of transaction.<br><br>Value for an OCT transaction:<br><br>- `internet`<br><br>**Constraints**: *Maximum Length*: `13` |
| `ReconciliationId` | `string` | Optional | Please check with Cybersource customer support to see if your merchant account is configured correctly so you<br>can include this field in your request.<br><br>* For Payouts: max length for FDCCompass is String (22).<br><br>**Constraints**: *Maximum Length*: `60` |
| `PayoutsOptions` | [`PayoutsOptions`](../../doc/models/payouts-options.md) | Optional | - |
| `TransactionReason` | `string` | Optional | Transaction reason code.<br><br>**Constraints**: *Maximum Length*: `4` |
| `PurposeOfPayment` | `string` | Optional | This field is applicable for AFT and OCT transactions. For list of supported values, please refer to Developer Guide.<br><br>**Constraints**: *Maximum Length*: `12` |
| `FundingOptions` | [`FundingOptions`](../../doc/models/funding-options.md) | Optional | - |
| `LanguageCode` | `string` | Optional | Contains the ISO 639-2 defined language Code<br><br>**Constraints**: *Maximum Length*: `10` |
| `PurchaseOptions` | [`PurchaseOptions3`](../../doc/models/purchase-options-3.md) | Optional | - |
| `AccountVerificationCode` | `List<string>` | Optional | Account verification code will inform what Payment Account Verification should be performed. With this array of codes, a merchant can choose à la carte what verifications to run. This field is optional, and the default is 1 if it is not passed in. This means that a full validation of the fields will be performed.<br>Valid verification codes:<br><br>- `1` = Full Account Verification (Card Account, CVN, CAVV, TAVV, Address, Name, eMail, Phone, Identity)<br>- `2` = Card Account Verification<br>- `3` = Address Verification<br>- `4` = Card Authentication Method (CAM) (Cryptogram)<br>- `5` = Cardholder Authentication Verification (CAVV)<br>- `6` = Cardholder Identity Verification<br>- `7` = CVV2 Verification<br>- `8` = eMail Verification<br>- `9` = Name Verification<br>- `10` = Phone Verification |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation61 processingInformation61 = new ProcessingInformation61
{
    BusinessApplicationId = "businessApplicationId8",
    NetworkRoutingOrder = "networkRoutingOrder6",
    CommerceIndicator = "commerceIndicator4",
    ReconciliationId = "reconciliationId4",
    PayoutsOptions = new PayoutsOptions
    {
        AcquirerMerchantId = "acquirerMerchantId8",
        AcquirerBin = "acquirerBin2",
        RetrievalReferenceNumber = "retrievalReferenceNumber6",
        AccountFundingReferenceId = "accountFundingReferenceId4",
        DeferredDateTime = "deferredDateTime6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

