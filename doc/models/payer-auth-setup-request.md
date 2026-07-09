
# Payer Auth Setup Request

*This model accepts additional fields of type object.*

## Structure

`PayerAuthSetupRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation48`](../../doc/models/client-reference-information-48.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation33`](../../doc/models/payment-information-33.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation57`](../../doc/models/processing-information-57.md) | Optional | - |
| `TokenInformation` | [`TokenInformation6`](../../doc/models/token-information-6.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PayerAuthSetupRequest payerAuthSetupRequest = new PayerAuthSetupRequest
{
    ClientReferenceInformation = new ClientReferenceInformation48
    {
        Code = "code4",
        PausedRequestId = "pausedRequestId2",
        Comments = "comments2",
        Partner = new Partner16
        {
            DeveloperId = "developerId0",
            SolutionId = "solutionId2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation33
    {
        Card = new Card121
        {
            ExpirationMonth = "expirationMonth4",
            ExpirationYear = "expirationYear0",
            Number = "number6",
            Type = "type4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedCard = new TokenizedCard15
        {
            TransactionType = "transactionType4",
            Type = "type0",
            ExpirationMonth = "expirationMonth0",
            ExpirationYear = "expirationYear4",
            Number = "number2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        FluidData = new FluidData4
        {
            MValue = "value0",
            KeySerialNumber = "keySerialNumber4",
            Descriptor = "descriptor0",
            Encoding = "encoding0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Customer = new Customer50
        {
            CustomerId = "customerId4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation57
    {
        PaymentSolution = "paymentSolution6",
        VisaCheckoutId = "visaCheckoutId6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenInformation = new TokenInformation6
    {
        TransientToken = "transientToken2",
        Jti = "jti6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

