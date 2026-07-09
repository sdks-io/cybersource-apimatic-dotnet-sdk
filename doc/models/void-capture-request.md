
# Void Capture Request

*This model accepts additional fields of type object.*

## Structure

`VoidCaptureRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation4`](../../doc/models/client-reference-information-4.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation9`](../../doc/models/payment-information-9.md) | Optional | - |
| `OrderInformation` | [`OrderInformation14`](../../doc/models/order-information-14.md) | Optional | - |
| `AgreementInformation` | [`AgreementInformation1`](../../doc/models/agreement-information-1.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation8`](../../doc/models/merchant-information-8.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation13`](../../doc/models/processing-information-13.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

VoidCaptureRequest voidCaptureRequest = new VoidCaptureRequest
{
    ClientReferenceInformation = new ClientReferenceInformation4
    {
        Code = "code4",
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
        TransactionId = "",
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
    AgreementInformation = new AgreementInformation1
    {
        AgreementId = "agreementId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantInformation = new MerchantInformation8
    {
        TransactionLocalDateTime = "transactionLocalDateTime4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

