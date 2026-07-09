
# Create Bundled Decision Manager Case Request

*This model accepts additional fields of type object.*

## Structure

`CreateBundledDecisionManagerCaseRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation48`](../../doc/models/client-reference-information-48.md) | Optional | - |
| `ProcessorInformation` | [`ProcessorInformation29`](../../doc/models/processor-information-29.md) | Optional | Contains information related to the payment processor. |
| `ProcessingInformation` | [`ProcessingInformation56`](../../doc/models/processing-information-56.md) | Optional | Decides whether to call Payer Authentication or Watchlist Screening service along with DM or not. |
| `PaymentInformation` | [`PaymentInformation31`](../../doc/models/payment-information-31.md) | Optional | Contains the payment data for this transaction. |
| `OrderInformation` | [`OrderInformation35`](../../doc/models/order-information-35.md) | Required | Contains detailed order-level information. |
| `BuyerInformation` | [`BuyerInformation37`](../../doc/models/buyer-information-37.md) | Optional | Contains information about the buyer. |
| `DeviceInformation` | [`DeviceInformation13`](../../doc/models/device-information-13.md) | Optional | - |
| `RiskInformation` | [`RiskInformation5`](../../doc/models/risk-information-5.md) | Optional | - |
| `TravelInformation` | [`TravelInformation9`](../../doc/models/travel-information-9.md) | Optional | - |
| `MerchantDefinedInformation` | [`List<MerchantDefinedInformation13>`](../../doc/models/merchant-defined-information-13.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation19`](../../doc/models/merchant-information-19.md) | Optional | - |
| `AcquirerInformation` | [`AcquirerInformation1`](../../doc/models/acquirer-information-1.md) | Optional | - |
| `RecurringPaymentInformation` | [`RecurringPaymentInformation`](../../doc/models/recurring-payment-information.md) | Optional | This object contains recurring payment information. |
| `ConsumerAuthenticationInformation` | [`ConsumerAuthenticationInformation4`](../../doc/models/consumer-authentication-information-4.md) | Optional | - |
| `WatchlistScreeningInformation` | [`WatchlistScreeningInformation`](../../doc/models/watchlist-screening-information.md) | Optional | - |
| `TokenInformation` | [`TokenInformation5`](../../doc/models/token-information-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CreateBundledDecisionManagerCaseRequest createBundledDecisionManagerCaseRequest = new CreateBundledDecisionManagerCaseRequest
{
    OrderInformation = new OrderInformation35
    {
        AmountDetails = new AmountDetails36
        {
            Currency = "currency0",
            TotalAmount = "totalAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PreOrder = "preOrder0",
        PreOrderDate = "preOrderDate2",
        CutoffDateTime = "cutoffDateTime8",
        Reordered = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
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
    ProcessorInformation = new ProcessorInformation29
    {
        Avs = new Avs3
        {
            Code = "code8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        CardVerification = new CardVerification2
        {
            ResultCode = "resultCode4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation56
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation31
    {
        Card = new Card120
        {
            Number = "number6",
            Type = "type4",
            Bin = "bin6",
            ExpirationMonth = "expirationMonth4",
            ExpirationYear = "expirationYear0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedCard = new TokenizedCard14
        {
            TransactionType = "transactionType4",
            Type = "type0",
            Number = "number2",
            ExpirationMonth = "expirationMonth0",
            ExpirationYear = "expirationYear4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Customer = new Customer
        {
            CustomerId = "customerId4",
            Id = "id0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Bank = new Bank
        {
            Account = new Account
            {
                Type = "type0",
                Number = "number8",
                EncoderId = "encoderId4",
                CheckNumber = "checkNumber6",
                CheckImageReferenceNumber = "checkImageReferenceNumber2",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            RoutingNumber = "routingNumber0",
            Iban = "iban2",
            SwiftCode = "swiftCode0",
            Code = "code6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Method = "method0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BuyerInformation = new BuyerInformation37
    {
        MerchantCustomerId = "merchantCustomerId4",
        Username = "username0",
        HashedPassword = "hashedPassword6",
        DateOfBirth = "dateOfBirth2",
        PersonalIdentification = new List<PersonalIdentification>
        {
            new PersonalIdentification
            {
                Type = "type2",
                Id = "id8",
                IssuedBy = "issuedBy6",
                VerificationResults = "verificationResults0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new PersonalIdentification
            {
                Type = "type2",
                Id = "id8",
                IssuedBy = "issuedBy6",
                VerificationResults = "verificationResults0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new PersonalIdentification
            {
                Type = "type2",
                Id = "id8",
                IssuedBy = "issuedBy6",
                VerificationResults = "verificationResults0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

