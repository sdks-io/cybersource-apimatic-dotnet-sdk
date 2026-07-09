
# Mit Void Request

*This model accepts additional fields of type object.*

## Structure

`MitVoidRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation9`](../../doc/models/payment-information-9.md) | Optional | - |
| `OrderInformation` | [`OrderInformation14`](../../doc/models/order-information-14.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation17`](../../doc/models/processing-information-17.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MitVoidRequest mitVoidRequest = new MitVoidRequest
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        Code = "code4",
        ReconciliationId = "reconciliationId2",
        PausedRequestId = "pausedRequestId2",
        TransactionId = "",
        Comments = "comments2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation9
    {
        PaymentType = new PaymentType3
        {
            Name = "name6",
            SubTypeName = "subTypeName0",
            Method = new Method2
            {
                Name = "name6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation14
    {
        AmountDetails = new AmountDetails5
        {
            TotalAmount = "totalAmount4",
            Currency = "currency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation17
    {
        PaymentId = "paymentId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

