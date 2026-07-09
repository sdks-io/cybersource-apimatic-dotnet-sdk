
# Create Credit Request

*This model accepts additional fields of type object.*

## Structure

`CreateCreditRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation11`](../../doc/models/processing-information-11.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation5`](../../doc/models/payment-information-5.md) | Optional | - |
| `OrderInformation` | [`OrderInformation8`](../../doc/models/order-information-8.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation2`](../../doc/models/buyer-information-2.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation3`](../../doc/models/device-information-3.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation4`](../../doc/models/merchant-information-4.md) | Optional | - |
| `AggregatorInformation` | [`AggregatorInformation1`](../../doc/models/aggregator-information-1.md) | Optional | - |
| `PointOfSaleInformation` | [`PointOfSaleInformation`](../../doc/models/point-of-sale-information.md) | Optional | - |
| `MerchantDefinedInformation` | [`List<MerchantDefinedInformation>`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `MerchantDefinedSecureInformation` | [`MerchantDefinedSecureInformation`](../../doc/models/merchant-defined-secure-information.md) | Optional | The object containing the secure data that the merchant defines. |
| `InstallmentInformation` | [`InstallmentInformation3`](../../doc/models/installment-information-3.md) | Optional | - |
| `TravelInformation` | [`TravelInformation`](../../doc/models/travel-information.md) | Optional | - |
| `RecipientInformation` | [`RecipientInformation1`](../../doc/models/recipient-information-1.md) | Optional | - |
| `SenderInformation` | [`SenderInformation1`](../../doc/models/sender-information-1.md) | Optional | - |
| `PromotionInformation` | [`PromotionInformation`](../../doc/models/promotion-information.md) | Optional | - |
| `ProcessorInformation` | [`ProcessorInformation5`](../../doc/models/processor-information-5.md) | Optional | - |
| `TokenInformation` | [`TokenInformation2`](../../doc/models/token-information-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CreateCreditRequest createCreditRequest = new CreateCreditRequest
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        Code = "12345678",
        ReconciliationId = "reconciliationId2",
        PausedRequestId = "pausedRequestId2",
        TransactionId = "transactionId6",
        Comments = "comments2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation11
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ActionTokenTypes = new List<string>
        {
            "actionTokenTypes2",
            "actionTokenTypes3",
        },
        CommerceIndicator = "commerceIndicator4",
        ProcessorId = "processorId2",
        PaymentSolution = "paymentSolution6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation5
    {
        Card = new Card4
        {
            Number = "4111111111111111",
            ExpirationMonth = "03",
            ExpirationYear = "2031",
            Type = "001",
            AccountEncoderId = "accountEncoderId8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Bank = new Bank2
        {
            Account = new Account3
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
        FluidData = new FluidData
        {
            KeySerialNumber = "keySerialNumber4",
            Descriptor = "descriptor0",
            MValue = "value0",
            Encoding = "encoding0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Customer = new Customer
        {
            CustomerId = "customerId4",
            Id = "id0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation8
    {
        AmountDetails = new AmountDetails9
        {
            TotalAmount = "200",
            Currency = "usd",
            DiscountAmount = "discountAmount2",
            DutyAmount = "dutyAmount2",
            GratuityAmount = "gratuityAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo2
        {
            Title = "title4",
            FirstName = "Test",
            MiddleName = "middleName6",
            LastName = "test",
            Company = new Company
            {
                Name = "name0",
                Address1 = "address18",
                Address2 = "address22",
                Locality = "locality0",
                AdministrativeArea = "administrativeArea6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Address1 = "test",
            Locality = "Ann Arbor",
            AdministrativeArea = "MI",
            PostalCode = "48104-2201",
            Country = "US",
            Email = "test@cybs.com",
            PhoneNumber = "9999999999",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShipTo = new ShipTo2
        {
            AdministrativeArea = "administrativeArea0",
            Country = "country8",
            PostalCode = "postalCode6",
            Email = "email2",
            County = "county8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem4>
        {
            new LineItem4
            {
                ProductCode = "productCode4",
                ProductName = "productName8",
                ProductSku = "productSku8",
                Quantity = 132,
                UnitPrice = "unitPrice8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        InvoiceDetails = new InvoiceDetails4
        {
            PurchaseOrderNumber = "purchaseOrderNumber8",
            PurchaseOrderDate = "purchaseOrderDate4",
            PurchaseContactName = "purchaseContactName4",
            Taxable = false,
            VatInvoiceReferenceNumber = "vatInvoiceReferenceNumber4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BuyerInformation = new BuyerInformation2
    {
        MerchantCustomerId = "merchantCustomerId4",
        VatRegistrationNumber = "vatRegistrationNumber0",
        DateOfBirth = "dateOfBirth2",
        Gender = "gender6",
        Language = "language2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

