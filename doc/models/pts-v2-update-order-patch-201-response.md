
# Pts V2 Update Order Patch 201 Response

*This model accepts additional fields of type object.*

## Structure

`PtsV2UpdateOrderPatch201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status of the submitted transaction.<br>Possible values:<br><br>- CREATED<br>- SAVED<br>- APPROVED<br>- VOIDED<br>- COMPLETED<br>- PAYER_ACTION_REQUIRED |
| `ProcessorInformation` | [`ProcessorInformation27`](../../doc/models/processor-information-27.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PtsV2UpdateOrderPatch201Response ptsV2UpdateOrderPatch201Response = new PtsV2UpdateOrderPatch201Response
{
    Status = "COMPLETED",
    ProcessorInformation = new ProcessorInformation27
    {
        TransactionId = "1234qwerty1234",
        NetworkTransactionId = "123qwerty123",
        PaymentUrl = "paymentUrl0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

