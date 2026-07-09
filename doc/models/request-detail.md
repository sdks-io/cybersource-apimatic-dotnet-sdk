
# Request Detail

Request Info Section

*This model accepts additional fields of type object.*

## Structure

`RequestDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestId` | `string` | Optional | An unique identification number assigned by CyberSource to identify the submitted request. |
| `CybersourceMerchantId` | `string` | Optional | Cybersource Merchant Id |
| `ProcessorMerchantId` | `string` | Optional | Cybersource Processor Merchant Id |
| `GroupName` | `string` | Optional | Group Name |
| `TransactionReferenceNumber` | `string` | Optional | Transaction Reference Number |
| `MerchantReferenceNumber` | `string` | Optional | Merchant Reference Number |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RequestDetail requestDetail = new RequestDetail
{
    RequestId = "12345678901234567890123456",
    CybersourceMerchantId = "Cybersource Merchant Id",
    ProcessorMerchantId = "Processor Merchant Id",
    GroupName = "996411990498708810001",
    TransactionReferenceNumber = "RZ3J9WCS9J33",
    MerchantReferenceNumber = "47882339",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

