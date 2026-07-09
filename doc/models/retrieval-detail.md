
# Retrieval Detail

*This model accepts additional fields of type object.*

## Structure

`RetrievalDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProcessorMerchantId` | `string` | Optional | Processor Merchant Id |
| `MerchantName` | `string` | Optional | Merchant Name |
| `TransactionReferenceNumber` | `string` | Optional | Transaction Reference Number |
| `MerchantReferenceNumber` | `string` | Optional | Merchant Reference Number |
| `NatureOfDispute` | `string` | Optional | Nature of Dispute |
| `AlertType` | `string` | Optional | Retrieval Alert Type |
| `Amount` | `string` | Optional | Retrieval Amount |
| `Sign` | `string` | Optional | Retrieval Sign |
| `Action` | `string` | Optional | Retrieval Action |
| `CardType` | `string` | Optional | Card Type |
| `OriginalSettlementTime` | `DateTime?` | Optional | Original Settlement Date |
| `TrackingNumber` | `string` | Optional | Tracking Number |
| `CurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `RequestId` | `string` | Optional | Request Id |
| `ResponseDueTime` | `DateTime?` | Optional | Response Due Date |
| `Time` | `DateTime?` | Optional | Retrieval Date |
| `ActionDescription` | `string` | Optional | Retrieval Action Description |
| `CustomerId` | `string` | Optional | Customer Id |
| `ReasonCode` | `string` | Optional | Retrieval Reason Code |
| `RepresentmentCpTime` | `DateTime?` | Optional | Representment CP Date |
| `Applications` | `string` | Optional | ICS Request Applications |
| `EventRequestedTime` | `DateTime?` | Optional | Event Request Date |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RetrievalDetail retrievalDetail = new RetrievalDetail
{
    ProcessorMerchantId = "processorMerchantId0",
    MerchantName = "merchantName0",
    TransactionReferenceNumber = "transactionReferenceNumber0",
    MerchantReferenceNumber = "merchantReferenceNumber8",
    NatureOfDispute = "natureOfDispute6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

