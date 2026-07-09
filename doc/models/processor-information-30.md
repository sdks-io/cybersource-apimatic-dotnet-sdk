
# Processor Information 30

*This model accepts additional fields of type object.*

## Structure

`ProcessorInformation30`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApprovalCode` | `string` | Optional | Issuer-generated approval code for the transaction.<br><br>**Constraints**: *Maximum Length*: `6` |
| `ResponseCode` | `string` | Optional | Transaction status from the processor.<br><br>**Constraints**: *Maximum Length*: `10` |
| `TransactionId` | `string` | Optional | Network transaction identifier (TID). This value can be used to identify a specific transaction when<br>you are discussing the transaction with your processor.<br><br>**Constraints**: *Maximum Length*: `40` |
| `SystemTraceAuditNumber` | `string` | Optional | This field is returned only for **American Express Direct** and **CyberSource through VisaNet**.<br>Returned by authorization and incremental authorization services.<br><br>#### American Express Direct<br><br>System trace audit number (STAN). This value identifies the transaction and is useful when investigating a<br>chargeback dispute.<br><br>#### CyberSource through VisaNet<br><br>System trace number that must be printed on the customer’s receipt.<br><br>**Constraints**: *Maximum Length*: `6` |
| `ResponseCodeSource` | `string` | Optional | Used by Visa only and contains the response source/reason code that identifies the source of the response decision.<br><br>**Constraints**: *Maximum Length*: `1` |
| `MerchantAdvice` | [`MerchantAdvice2`](../../doc/models/merchant-advice-2.md) | Optional | - |
| `Avs` | [`Avs4`](../../doc/models/avs-4.md) | Optional | - |
| `Customer` | [`Customer54`](../../doc/models/customer-54.md) | Optional | - |
| `ElectronicVerificationResults` | [`ElectronicVerificationResults1`](../../doc/models/electronic-verification-results-1.md) | Optional | - |
| `CardVerification` | [`CardVerification1`](../../doc/models/card-verification-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessorInformation30 processorInformation30 = new ProcessorInformation30
{
    ApprovalCode = "approvalCode2",
    ResponseCode = "responseCode2",
    TransactionId = "transactionId2",
    SystemTraceAuditNumber = "systemTraceAuditNumber4",
    ResponseCodeSource = "responseCodeSource6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

