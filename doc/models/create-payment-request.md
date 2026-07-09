
# Create Payment Request

*This model accepts additional fields of type object.*

## Structure

`CreatePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation`](../../doc/models/processing-information.md) | Optional | - |
| `IssuerInformation` | [`IssuerInformation`](../../doc/models/issuer-information.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation`](../../doc/models/payment-information.md) | Optional | - |
| `OrderInformation` | [`OrderInformation`](../../doc/models/order-information.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation`](../../doc/models/buyer-information.md) | Optional | - |
| `SenderInformation` | [`SenderInformation`](../../doc/models/sender-information.md) | Optional | - |
| `RecipientInformation` | [`RecipientInformation`](../../doc/models/recipient-information.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation`](../../doc/models/device-information.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation`](../../doc/models/merchant-information.md) | Optional | - |
| `AggregatorInformation` | [`AggregatorInformation`](../../doc/models/aggregator-information.md) | Optional | - |
| `ConsumerAuthenticationInformation` | [`ConsumerAuthenticationInformation`](../../doc/models/consumer-authentication-information.md) | Optional | - |
| `PointOfSaleInformation` | [`PointOfSaleInformation`](../../doc/models/point-of-sale-information.md) | Optional | - |
| `MerchantDefinedInformation` | [`List<MerchantDefinedInformation>`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `MerchantDefinedSecureInformation` | [`MerchantDefinedSecureInformation`](../../doc/models/merchant-defined-secure-information.md) | Optional | The object containing the secure data that the merchant defines. |
| `InstallmentInformation` | [`InstallmentInformation`](../../doc/models/installment-information.md) | Optional | - |
| `TravelInformation` | [`TravelInformation`](../../doc/models/travel-information.md) | Optional | - |
| `HealthCareInformation` | [`HealthCareInformation`](../../doc/models/health-care-information.md) | Optional | - |
| `PromotionInformation` | [`PromotionInformation`](../../doc/models/promotion-information.md) | Optional | - |
| `TokenInformation` | [`TokenInformation`](../../doc/models/token-information.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails1`](../../doc/models/invoice-details-1.md) | Optional | invoice Details |
| `ProcessorInformation` | [`ProcessorInformation`](../../doc/models/processor-information.md) | Optional | Processor Information |
| `AgreementInformation` | [`AgreementInformation`](../../doc/models/agreement-information.md) | Optional | - |
| `RiskInformation` | [`RiskInformation`](../../doc/models/risk-information.md) | Optional | This object is only needed when you are requesting both payment and DM services at same time. |
| `AcquirerInformation` | [`AcquirerInformation`](../../doc/models/acquirer-information.md) | Optional | - |
| `RecurringPaymentInformation` | [`RecurringPaymentInformation`](../../doc/models/recurring-payment-information.md) | Optional | This object contains recurring payment information. |
| `UnscheduledPaymentInformation` | [`UnscheduledPaymentInformation`](../../doc/models/unscheduled-payment-information.md) | Optional | - |
| `HostedPaymentInformation` | [`HostedPaymentInformation`](../../doc/models/hosted-payment-information.md) | Optional | - |
| `WatchlistScreeningInformation` | [`WatchlistScreeningInformation`](../../doc/models/watchlist-screening-information.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CreatePaymentRequest createPaymentRequest = new CreatePaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        Code = "TC50171_3",
        ReconciliationId = "reconciliationId2",
        PausedRequestId = "pausedRequestId2",
        TransactionId = "transactionId6",
        Comments = "comments2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        EnableEscrowOption = false,
        ActionTokenTypes = new List<string>
        {
            "actionTokenTypes2",
            "actionTokenTypes3",
        },
        BinSource = "binSource8",
        Capture = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IssuerInformation = new IssuerInformation
    {
        DiscretionaryData = "discretionaryData8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation
    {
        Card = new Card
        {
            Number = "5555555555554444",
            ExpirationMonth = "12",
            ExpirationYear = "2031",
            Type = "002",
            UseAs = "useAs8",
            SecurityCode = "123",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedCard = new TokenizedCard
        {
            Number = "number2",
            ExpirationMonth = "expirationMonth0",
            ExpirationYear = "expirationYear4",
            Type = "type0",
            Cryptogram = "cryptogram0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedPaymentMethod = new TokenizedPaymentMethod
        {
            Id = "id0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        DirectDebit = new DirectDebit
        {
            Mandate = new Mandate
            {
                ClearingDate = "clearingDate6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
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
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation
    {
        ExtensionDays = "extensionDays8",
        AmountDetails = new AmountDetails
        {
            RefundBalance = "refundBalance2",
            GiftWrapAmount = "giftWrapAmount6",
            InvoiceAmount = "invoiceAmount2",
            TotalAmount = "102.21",
            SubTotalAmount = "subTotalAmount0",
            Currency = "USD",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo
        {
            FirstName = "RTS",
            LastName = "VDP",
            MiddleName = "middleName6",
            NameSuffix = "nameSuffix8",
            Title = "title4",
            Address1 = "201 S. Division St.",
            Locality = "Ann Arbor",
            AdministrativeArea = "MI",
            PostalCode = "48104-2201",
            Country = "US",
            District = "MI",
            BuildingNumber = "123",
            Email = "test@cybs.com",
            PhoneNumber = "999999999",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShipTo = new ShipTo
        {
            Title = "title0",
            FirstName = "firstName0",
            MiddleName = "middleName2",
            LastName = "lastName8",
            Address1 = "address12",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem>
        {
            new LineItem
            {
                ProductCode = "productCode4",
                ProductName = "productName8",
                ProductSku = "productSku8",
                Quantity = 132,
                UnitPrice = "unitPrice8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

