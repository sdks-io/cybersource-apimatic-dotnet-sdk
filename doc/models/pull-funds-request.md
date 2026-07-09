
# Pull Funds Request

*This model accepts additional fields of type object.*

## Structure

`PullFundsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation64`](../../doc/models/client-reference-information-64.md) | Optional | - |
| `OrderInformation` | [`OrderInformation45`](../../doc/models/order-information-45.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation63`](../../doc/models/processing-information-63.md) | Optional | - |
| `RecipientInformation` | [`RecipientInformation5`](../../doc/models/recipient-information-5.md) | Optional | - |
| `SenderInformation` | [`SenderInformation4`](../../doc/models/sender-information-4.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation42`](../../doc/models/buyer-information-42.md) | Optional | - |
| `AggregatorInformation` | [`AggregatorInformation8`](../../doc/models/aggregator-information-8.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation23`](../../doc/models/merchant-information-23.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PullFundsRequest pullFundsRequest = new PullFundsRequest
{
    ClientReferenceInformation = new ClientReferenceInformation64
    {
        Code = "33557799",
        ApplicationName = "EXAMPLE API",
        ApplicationVersion = "V1",
        ApplicationUser = "example_user",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation45
    {
        AmountDetails = new AmountDetails43
        {
            TotalAmount = "53.00",
            Currency = "USD",
            ServiceFee = "serviceFee8",
            ForeignExchangeFee = "foreignExchangeFee4",
            Surcharge = new Surcharge2
            {
                Amount = "amount6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        IsCryptoCurrencyPurchase = "isCryptoCurrencyPurchase4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation63
    {
        BusinessApplicationId = "WT",
        CommerceIndicator = "INTERNET",
        FundingOptions = new AftFundingOptions
        {
            Initiator = new Initiator30
            {
                OriginatorInitiatedTransaction = new OriginatorInitiatedTransaction
                {
                    OriginalTransactionId = "originalTransactionId0",
                    Reason = "reason4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Type = "type4",
                StoredCredentialUsed = false,
                CredentialStoredOnFile = false,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        RecurringOptions = new RecurringOptions4
        {
            FirstRecurringPayment = false,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PurposeOfPayment = "example",
        PayoutsOptions = new PayoutsOptions1
        {
            RetrievalReferenceNumber = "retrievalReferenceNumber6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    RecipientInformation = new RecipientInformation5
    {
        AdministrativeArea = "TX",
        PostalCode = "postalCode8",
        Country = "US",
        PersonalIdentification = new PersonalIdentification31
        {
            IssuingCountry = "issuingCountry6",
            Id = "id8",
            Type = "type2",
            PersonalIdType = "personalIdType8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        FirstName = "Jennifer",
        MiddleInitial = "M",
        LastName = "Doe",
        Address1 = "123 Main St",
        Address2 = "Suite 4000",
        IdentificationNumber = "1234567890",
        Type = "I",
        Descriptor = "Jennifer1234",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SenderInformation = new SenderInformation4
    {
        PostalCode = "94440",
        FirstName = "John",
        MiddleInitial = "A",
        MiddleName = "middleName4",
        LastName = "Doe",
        Address1 = "567 Paseo Padre Boulevard",
        Address2 = "Apt 4",
        Locality = "Foster City",
        AdministrativeArea = "CA",
        Country = "US",
        PaymentInformation = new PaymentInformation38
        {
            Card = new Card127
            {
                Type = "001",
                SecurityCode = "123",
                Number = "4111111111111111",
                ExpirationMonth = "12",
                ExpirationYear = "2035",
            },
            AccountType = "30",
        },
        PersonalIdentification = new PersonalIdentification32
        {
            IssuingCountry = "US",
            Id = "123abc",
            Type = "TXIN",
            PersonalIdType = "I",
        },
        ReferenceNumber = "123456",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

