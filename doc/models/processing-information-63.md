
# Processing Information 63

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation63`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CommerceIndicator` | `string` | Optional | Type of transaction. This field identifies the level of security used in an electronic commerce transaction over an open network (for example, the internet).<br><br>Values for a Payouts transaction:  <br>`INTERNET`, `RECURRING`, `RECURRING_INTERNET`, `VBV_FAILURE`, `VBV_ATTEMPTED`, `VBV`, `SPA_FAILURE`, `SPA_ATTEMPTED`, `SPA`<br><br>If no value is entered this field will set a default value = `INTERNET`.<br><br>**Constraints**: *Maximum Length*: `18` |
| `FundingOptions` | [`AftFundingOptions`](../../doc/models/aft-funding-options.md) | Optional | - |
| `RecurringOptions` | [`RecurringOptions4`](../../doc/models/recurring-options-4.md) | Optional | - |
| `BusinessApplicationId` | `string` | Required | Payouts transaction type.<br><br>Possible Values:<br><br>- `AA` = Account to account<br>- `PP` = Person to person<br>- `TU` = Top-up for enhanced prepaid loads<br>- `WT` = Wallet transfer<br>- `BI` = Bank-Initiated<br>- `FT` = Funds Transfer<br>- `FD` = Funds Disbursement<br>- `MP` = Merchant Payment<br>- `PD` = Payroll Disbursement<br>- `LA` = Liquid Assets<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `PurposeOfPayment` | `string` | Optional | Visa Direct  <br>Purpose of payment is required in certain markets to clearly identify the purpose of the payment based on the standard values defined for respective market.<br><br>**Constraints**: *Maximum Length*: `12` |
| `PayoutsOptions` | [`PayoutsOptions1`](../../doc/models/payouts-options-1.md) | Optional | - |
| `LanguageCode` | `string` | Optional | Contains the ISO 639-2 defined language Code<br><br>**Constraints**: *Maximum Length*: `3` |
| `AccountVerificationCode` | `List<string>` | Optional | Account verification code will inform what Payment Account Verification should be performed. With this array of codes, a merchant can choose à la carte what verifications to run. This field is optional, and the default is 1 if it is not passed in. This means that a full validation of the fields will be performed.<br>Valid verification codes:<br><br>- `1` = Full Account Verification (Card Account, CVN, CAVV, TAVV, Address, Name, eMail, Phone, Identity)<br>- `2` = Card Account Verification<br>- `3` = Address Verification<br>- `4` = Card Authentication Method (CAM) (Cryptogram)<br>- `5` = Cardholder Authentication Verification (CAVV)<br>- `6` = Cardholder Identity Verification<br>- `7` = CVV2 Verification<br>- `8` = eMail Verification<br>- `9` = Name Verification<br>- `10` = Phone Verification |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation63 processingInformation63 = new ProcessingInformation63
{
    BusinessApplicationId = "businessApplicationId4",
    CommerceIndicator = "commerceIndicator0",
    FundingOptions = new AftFundingOptions
    {
        Initiator = new Initiator30
        {
            OriginatorInitiatedTransaction = new OriginatorInitiatedTransaction
            {
                OriginalTransactionId = "originalTransactionId0",
                Reason = "reason4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Type = "type4",
            StoredCredentialUsed = false,
            CredentialStoredOnFile = false,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    RecurringOptions = new RecurringOptions4
    {
        FirstRecurringPayment = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PurposeOfPayment = "purposeOfPayment0",
    PayoutsOptions = new PayoutsOptions1
    {
        RetrievalReferenceNumber = "retrievalReferenceNumber6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

