
# Create Billing Agreement

*This model accepts additional fields of type object.*

## Structure

`CreateBillingAgreement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AgreementInformation` | [`AgreementInformation6`](../../doc/models/agreement-information-6.md) | Optional | - |
| `ClientReferenceInformation` | [`ClientReferenceInformation28`](../../doc/models/client-reference-information-28.md) | Optional | - |
| `AggregatorInformation` | [`AggregatorInformation5`](../../doc/models/aggregator-information-5.md) | Optional | - |
| `ConsumerAuthenticationInformation` | [`ConsumerAuthenticationInformation2`](../../doc/models/consumer-authentication-information-2.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation7`](../../doc/models/device-information-7.md) | Optional | - |
| `InstallmentInformation` | [`InstallmentInformation4`](../../doc/models/installment-information-4.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation12`](../../doc/models/merchant-information-12.md) | Optional | - |
| `OrderInformation` | [`OrderInformation20`](../../doc/models/order-information-20.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation16`](../../doc/models/payment-information-16.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation19`](../../doc/models/processing-information-19.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation6`](../../doc/models/buyer-information-6.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CreateBillingAgreement createBillingAgreement = new CreateBillingAgreement
{
    AgreementInformation = new AgreementInformation6
    {
        Id = "id2",
        DateSigned = "dateSigned2",
        Type = Type1.Split,
        Frequency = Frequency.Adhoc,
        OccurrencesPerPeriod = 90,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ClientReferenceInformation = new ClientReferenceInformation28
    {
        Code = "code4",
        ReconciliationId = "reconciliationId2",
        PausedRequestId = "pausedRequestId2",
        TransactionId = "transactionId6",
        Comments = "comments2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AggregatorInformation = new AggregatorInformation5
    {
        Name = "name0",
        SubMerchant = new SubMerchant
        {
            CardAcceptorId = "cardAcceptorId0",
            Id = "id6",
            Name = "name6",
            Address1 = "address16",
            Locality = "locality4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ConsumerAuthenticationInformation = new ConsumerAuthenticationInformation2
    {
        AuthenticationTransactionContextId = "authenticationTransactionContextId4",
        Cavv = "cavv2",
        TransactionToken = "transactionToken0",
        Xid = "xid4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    DeviceInformation = new DeviceInformation7
    {
        HttpAcceptBrowserValue = "httpAcceptBrowserValue6",
        IpAddress = "ipAddress6",
        UserAgentBrowserValue = "userAgentBrowserValue6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

