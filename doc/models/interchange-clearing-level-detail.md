
# Interchange Clearing Level Detail

*This model accepts additional fields of type object.*

## Structure

`InterchangeClearingLevelDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestId` | `string` | Optional | - |
| `OrganizationId` | `string` | Optional | - |
| `AccountId` | `string` | Optional | - |
| `ProcessorMerchantId` | `string` | Optional | - |
| `TransactionReferenceNumber` | `string` | Optional | - |
| `MerchantReferenceNumber` | `string` | Optional | - |
| `AccountSuffix` | `string` | Optional | - |
| `PaymentSubType` | `string` | Optional | - |
| `PaymentSubTypeDescription` | `string` | Optional | - |
| `TransactionTime` | `DateTime?` | Optional | - |
| `ProcessedTime` | `DateTime?` | Optional | - |
| `TransactionType` | `string` | Optional | - |
| `Amount` | `string` | Optional | - |
| `CurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `PriceType` | `string` | Optional | - |
| `PriceAmountOne` | `string` | Optional | - |
| `PriceAmountTwo` | `string` | Optional | - |
| `ReClass` | `string` | Optional | - |
| `SettlementTime` | `DateTime?` | Optional | - |
| `SettlementProcessor` | `string` | Optional | - |
| `MerchantBatchNumber` | `string` | Optional | - |
| `ClearedLevel` | `string` | Optional | - |
| `BillbackReasonCode` | `string` | Optional | - |
| `BillbackReasonDescription` | `string` | Optional | - |
| `MerchantPricedLevel` | `string` | Optional | - |
| `DiscountRate` | `string` | Optional | - |
| `DiscountAmount` | `string` | Optional | - |
| `ClearingRateAmountOne` | `string` | Optional | - |
| `ClearingRateAmountTwo` | `string` | Optional | - |
| `ClearingRateAmountThree` | `string` | Optional | - |
| `ClearingRateCurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `InterchangeAmount` | `string` | Optional | - |
| `BillbackAmount` | `string` | Optional | - |
| `SettlementAmount` | `string` | Optional | - |
| `SettlementCurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `ConversionRate` | `string` | Optional | - |
| `DeltaCost` | `string` | Optional | - |
| `SurchargeAmount` | `string` | Optional | - |
| `PercentRateCharged` | `string` | Optional | - |
| `PerTransactionCharged` | `string` | Optional | - |
| `DowngradeReasonCode` | `string` | Optional | - |
| `ProcessTime` | `DateTime?` | Optional | - |
| `AuthCode` | `string` | Optional | - |
| `BatchTime` | `DateTime?` | Optional | - |
| `ProcessorBatchNumber` | `string` | Optional | - |
| `CardIndicator` | `string` | Optional | - |
| `MinimumUnit` | `int?` | Optional | - |
| `MinimumUnitCurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `CreditDeltaIndicator` | `string` | Optional | - |
| `FeeCategory` | `string` | Optional | - |
| `ApplicationName` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InterchangeClearingLevelDetail interchangeClearingLevelDetail = new InterchangeClearingLevelDetail
{
    RequestId = "requestId6",
    OrganizationId = "organizationId0",
    AccountId = "accountId4",
    ProcessorMerchantId = "processorMerchantId4",
    TransactionReferenceNumber = "transactionReferenceNumber4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

