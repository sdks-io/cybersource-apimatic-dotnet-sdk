
# Chargeback Detail

*This model accepts additional fields of type object.*

## Structure

`ChargebackDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProcessorMerchantId` | `string` | Optional | Processor Merchant Id |
| `MerchantName` | `string` | Optional | Merchant Name |
| `TransactionReferenceNumber` | `string` | Optional | Transaction Reference Number |
| `MerchantReferenceNumber` | `string` | Optional | Merchant Reference Number |
| `NatureOfDispute` | `string` | Optional | Nature of Dispute |
| `AlertType` | `string` | Optional | Chargeback Alert Type |
| `Amount` | `string` | Optional | Chargeback Amount |
| `Sign` | `string` | Optional | Chargeback Sign |
| `Action` | `string` | Optional | Chargeback Action |
| `CardType` | `string` | Optional | Card Type |
| `OriginalSettlementTime` | `DateTime?` | Optional | Original Settlement Date |
| `TrackingNumber` | `string` | Optional | Tracking Number |
| `CurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `RequestId` | `string` | Optional | Request Id |
| `ResponseDueTime` | `DateTime?` | Optional | Response Due Date |
| `Time` | `DateTime?` | Optional | Chargeback Date |
| `ActionDescription` | `string` | Optional | Chargeback Action Description |
| `CustomerId` | `string` | Optional | Customer Id |
| `ReasonCode` | `string` | Optional | Chargeback Reason Code |
| `RepresentmentCpTime` | `DateTime?` | Optional | Representment CP Date |
| `Applications` | `string` | Optional | ICS Request Applications |
| `EventRequestedTime` | `DateTime?` | Optional | Event Request Date |
| `PreDisputeFlag` | `string` | Optional | Pre Dispute Flag |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ChargebackDetail chargebackDetail = new ChargebackDetail
{
    ProcessorMerchantId = "processorMerchantId6",
    MerchantName = "merchantName6",
    TransactionReferenceNumber = "transactionReferenceNumber6",
    MerchantReferenceNumber = "merchantReferenceNumber2",
    NatureOfDispute = "natureOfDispute2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

