
# Validate Request

*This model accepts additional fields of type object.*

## Structure

`ValidateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation48`](../../doc/models/client-reference-information-48.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation57`](../../doc/models/processing-information-57.md) | Optional | - |
| `OrderInformation` | [`OrderInformation39`](../../doc/models/order-information-39.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation35`](../../doc/models/payment-information-35.md) | Optional | - |
| `ConsumerAuthenticationInformation` | [`ConsumerAuthenticationInformation9`](../../doc/models/consumer-authentication-information-9.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation15`](../../doc/models/device-information-15.md) | Optional | - |
| `TokenInformation` | [`TokenInformation5`](../../doc/models/token-information-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ValidateRequest validateRequest = new ValidateRequest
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
    ProcessingInformation = new ProcessingInformation57
    {
        PaymentSolution = "paymentSolution6",
        VisaCheckoutId = "visaCheckoutId6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation39
    {
        AmountDetails = new AmountDetails40
        {
            Currency = "currency0",
            TotalAmount = "totalAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation35
    {
        Card = new Card123
        {
            Type = "type4",
            ExpirationMonth = "expirationMonth4",
            ExpirationYear = "expirationYear0",
            Number = "number6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedCard = new TokenizedCard17
        {
            TransactionType = "transactionType4",
            Type = "type0",
            ExpirationMonth = "expirationMonth0",
            ExpirationYear = "expirationYear4",
            Number = "number2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        FluidData = new FluidData
        {
            KeySerialNumber = "keySerialNumber4",
            Descriptor = "descriptor0",
            MValue = "value0",
            Encoding = "encoding0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Customer = new Customer51
        {
            CustomerId = "customerId4",
            Id = "id0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ConsumerAuthenticationInformation = new ConsumerAuthenticationInformation9
    {
        AuthenticationTransactionId = "authenticationTransactionId8",
        AuthenticationTransactionContext = "authenticationTransactionContext0",
        OtpToken = "otpToken6",
        ResponseAccessToken = "responseAccessToken6",
        SignedParesStatusReason = "signedParesStatusReason4",
        SignedPares = "signedPares2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

