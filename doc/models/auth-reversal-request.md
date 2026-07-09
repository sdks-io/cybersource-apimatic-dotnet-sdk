
# Auth Reversal Request

*This model accepts additional fields of type object.*

## Structure

`AuthReversalRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation4`](../../doc/models/client-reference-information-4.md) | Optional | - |
| `ReversalInformation` | [`ReversalInformation`](../../doc/models/reversal-information.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation3`](../../doc/models/processing-information-3.md) | Optional | - |
| `OrderInformation` | [`OrderInformation4`](../../doc/models/order-information-4.md) | Optional | - |
| `PointOfSaleInformation` | [`PointOfSaleInformation2`](../../doc/models/point-of-sale-information-2.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation3`](../../doc/models/payment-information-3.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation1`](../../doc/models/device-information-1.md) | Optional | - |
| `ProcessorInformation` | [`ProcessorInformation3`](../../doc/models/processor-information-3.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

AuthReversalRequest authReversalRequest = new AuthReversalRequest
{
    ClientReferenceInformation = new ClientReferenceInformation4
    {
        Code = "TC50171_3",
        PausedRequestId = "pausedRequestId2",
        Comments = "comments2",
        Partner = new Partner2
        {
            DeveloperId = "developerId0",
            SolutionId = "solutionId2",
            ThirdPartyCertificationNumber = "thirdPartyCertificationNumber6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ApplicationName = "applicationName2",
        TransactionId = "code",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ReversalInformation = new ReversalInformation
    {
        AmountDetails = new AmountDetails5
        {
            TotalAmount = "102.21",
            Currency = "currency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Reason = "testing",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation3
    {
        PaymentSolution = "paymentSolution6",
        ReconciliationId = "reconciliationId4",
        LinkId = "linkId8",
        ReportGroup = "reportGroup4",
        VisaCheckoutId = "visaCheckoutId6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation4
    {
        AmountDetails = new AmountDetails6
        {
            ServiceFeeAmount = "serviceFeeAmount2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem1>
        {
            new LineItem1
            {
                Quantity = 132,
                UnitPrice = "unitPrice8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PointOfSaleInformation = new PointOfSaleInformation2
    {
        Emv = new Emv2
        {
            Tags = "tags4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

