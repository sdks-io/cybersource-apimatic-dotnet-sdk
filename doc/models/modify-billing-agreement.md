
# Modify Billing Agreement

*This model accepts additional fields of type object.*

## Structure

`ModifyBillingAgreement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AgreementInformation` | [`AgreementInformation8`](../../doc/models/agreement-information-8.md) | Optional | - |
| `ClientReferenceInformation` | [`ClientReferenceInformation28`](../../doc/models/client-reference-information-28.md) | Optional | - |
| `AggregatorInformation` | [`AggregatorInformation5`](../../doc/models/aggregator-information-5.md) | Optional | - |
| `ConsumerAuthenticationInformation` | [`ConsumerAuthenticationInformation2`](../../doc/models/consumer-authentication-information-2.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation7`](../../doc/models/device-information-7.md) | Optional | - |
| `InstallmentInformation` | [`InstallmentInformation4`](../../doc/models/installment-information-4.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation12`](../../doc/models/merchant-information-12.md) | Optional | - |
| `OrderInformation` | [`OrderInformation20`](../../doc/models/order-information-20.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation16`](../../doc/models/payment-information-16.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation20`](../../doc/models/processing-information-20.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation7`](../../doc/models/buyer-information-7.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ModifyBillingAgreement modifyBillingAgreement = new ModifyBillingAgreement
{
    AgreementInformation = new AgreementInformation8
    {
        Id = "G8UD2OKG49UW",
        ESignIndicator = "y",
        Type = Type1.Split,
        Frequency = Frequency.Adhoc,
        DateRevoked = "dateRevoked0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ClientReferenceInformation = new ClientReferenceInformation28
    {
        Code = "TC84105-1",
        ReconciliationId = "reconciliationId2",
        PausedRequestId = "pausedRequestId2",
        TransactionId = "transactionId6",
        Comments = "comments2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AggregatorInformation = new AggregatorInformation5
    {
        Name = "aggregatorname",
        SubMerchant = new SubMerchant
        {
            CardAcceptorId = "cardAcceptorId0",
            Id = "id6",
            Name = "rupay",
            Address1 = "address16",
            Locality = "locality4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ConsumerAuthenticationInformation = new ConsumerAuthenticationInformation2
    {
        AuthenticationTransactionContextId = "100000000000000000000000025253",
        Cavv = "cavv2",
        TransactionToken = "AxjzbwSTcz9aHyOIL490/949UafAxfvksgAxHXa2/+xcVZ0CtA+AbkvF",
        Xid = "xid4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    DeviceInformation = new DeviceInformation7
    {
        HttpAcceptBrowserValue = "http",
        IpAddress = "10.10.10.10",
        UserAgentBrowserValue = "safari",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InstallmentInformation = new InstallmentInformation4
    {
        Identifier = "1000000",
        PaymentType = "1",
    },
    MerchantInformation = new MerchantInformation12
    {
        CancelUrl = "https://www.valid.merchant.redirect.url.from.request.html?actioncancel",
        SuccessUrl = "https://www.valid.merchant.redirect.url.from.request.html?actionsuccess",
        FailureUrl = "https://www.valid.merchant.redirect.url.from.request.html?actionfailure",
    },
    OrderInformation = new OrderInformation20
    {
        AmountDetails = new AmountDetails23
        {
            TotalAmount = "100.00",
            Currency = "INR",
        },
        BillTo = new BillTo7
        {
            Address1 = "808 Metro Blvd",
            Address2 = "Suite A101",
            AdministrativeArea = "CA",
            Company = "Cybersource Trading Inc.",
            Country = "US",
            County = "San Francisco",
            District = "SF",
            Email = "srbuyeroffice@cybs.com",
            FirstName = "Comet",
            MiddleName = "Foster",
            LastName = "Bowditch",
            Locality = "San Francisco",
            PhoneNumber = "16501234567",
            PostalCode = "944041234",
            Title = "Senior Buyer",
        },
    },
    PaymentInformation = new PaymentInformation16
    {
        Card = new Card8
        {
            ExpirationMonth = "12",
            ExpirationYear = "2031",
            Number = "5082794233463",
            SecurityCode = "123",
            Type = "061",
        },
        PaymentType = new PaymentType13
        {
            Method = new Method13
            {
                Name = "SENTENIAL",
            },
            Name = "directDebitBacs",
        },
        Bank = new Bank7
        {
            Account = new Account9
            {
                Number = "1234567890ABCDEFGHIJ0123456789",
            },
            Iban = "NL51ABNC1122334455",
            SwiftCode = "ABNCNL2AGMK",
            Scheme = "bacs",
        },
    },
    ProcessingInformation = new ProcessingInformation20
    {
        CommerceIndicator = "rpy",
        ActionList = new List<string>
        {
            "UPDATE_AGREEMENT",
        },
    },
    BuyerInformation = new BuyerInformation7
    {
        DateOfBirth = "19990101",
        Gender = "F",
        Language = "en",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

