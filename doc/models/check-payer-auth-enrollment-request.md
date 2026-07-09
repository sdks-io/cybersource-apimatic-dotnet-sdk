
# Check Payer Auth Enrollment Request

*This model accepts additional fields of type object.*

## Structure

`CheckPayerAuthEnrollmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation48`](../../doc/models/client-reference-information-48.md) | Optional | - |
| `OrderInformation` | [`OrderInformation37`](../../doc/models/order-information-37.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation34`](../../doc/models/payment-information-34.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation57`](../../doc/models/processing-information-57.md) | Optional | - |
| `TokenInformation` | [`TokenInformation6`](../../doc/models/token-information-6.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation38`](../../doc/models/buyer-information-38.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation14`](../../doc/models/device-information-14.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation19`](../../doc/models/merchant-information-19.md) | Optional | - |
| `AcquirerInformation` | [`AcquirerInformation1`](../../doc/models/acquirer-information-1.md) | Optional | - |
| `RecurringPaymentInformation` | [`RecurringPaymentInformation`](../../doc/models/recurring-payment-information.md) | Optional | This object contains recurring payment information. |
| `ConsumerAuthenticationInformation` | [`ConsumerAuthenticationInformation4`](../../doc/models/consumer-authentication-information-4.md) | Optional | - |
| `RiskInformation` | [`RiskInformation7`](../../doc/models/risk-information-7.md) | Optional | - |
| `TravelInformation` | [`TravelInformation10`](../../doc/models/travel-information-10.md) | Optional | - |
| `MerchantDefinedInformation` | [`List<MerchantDefinedInformation13>`](../../doc/models/merchant-defined-information-13.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CheckPayerAuthEnrollmentRequest checkPayerAuthEnrollmentRequest = new CheckPayerAuthEnrollmentRequest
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
    OrderInformation = new OrderInformation37
    {
        AmountDetails = new AmountDetails38
        {
            Currency = "currency0",
            TotalAmount = "totalAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PreOrder = "preOrder0",
        PreOrderDate = "preOrderDate2",
        Reordered = false,
        ShipTo = new ShipTo27
        {
            Address1 = "address12",
            Address2 = "address26",
            Address3 = "address34",
            AdministrativeArea = "administrativeArea0",
            Country = "country8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation34
    {
        Card = new Card121
        {
            ExpirationMonth = "expirationMonth4",
            ExpirationYear = "expirationYear0",
            Number = "number6",
            Type = "type4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedCard = new TokenizedCard16
        {
            TransactionType = "transactionType4",
            Type = "type0",
            ExpirationMonth = "expirationMonth0",
            ExpirationYear = "expirationYear4",
            Cryptogram = "cryptogram0",
            SecurityCode = "securityCode6",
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
        Customer = new Customer51
        {
            CustomerId = "customerId4",
            Id = "id0",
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

