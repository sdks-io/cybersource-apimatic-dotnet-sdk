
# Refund Payment Request

*This model accepts additional fields of type object.*

## Structure

`RefundPaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation10`](../../doc/models/client-reference-information-10.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation7`](../../doc/models/processing-information-7.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation5`](../../doc/models/payment-information-5.md) | Optional | - |
| `OrderInformation` | [`OrderInformation8`](../../doc/models/order-information-8.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation2`](../../doc/models/buyer-information-2.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation3`](../../doc/models/device-information-3.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation4`](../../doc/models/merchant-information-4.md) | Optional | - |
| `AggregatorInformation` | [`AggregatorInformation1`](../../doc/models/aggregator-information-1.md) | Optional | - |
| `PointOfSaleInformation` | [`PointOfSaleInformation8`](../../doc/models/point-of-sale-information-8.md) | Optional | - |
| `MerchantDefinedInformation` | [`List<MerchantDefinedInformation>`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `TravelInformation` | [`TravelInformation3`](../../doc/models/travel-information-3.md) | Optional | - |
| `PromotionInformation` | [`PromotionInformation`](../../doc/models/promotion-information.md) | Optional | - |
| `ProcessorInformation` | [`ProcessorInformation5`](../../doc/models/processor-information-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

RefundPaymentRequest refundPaymentRequest = new RefundPaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation10
    {
        Code = "Testing-VDP-Payments-Refund",
        ReconciliationId = "reconciliationId2",
        ReturnReconciliationId = "returnReconciliationId8",
        PausedRequestId = "pausedRequestId2",
        TransactionId = "transactionId6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation7
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        PaymentSolution = "paymentSolution6",
        ReconciliationId = "reconciliationId4",
        LinkId = "linkId8",
        ReportGroup = "reportGroup4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation5
    {
        Card = new Card4
        {
            Number = "number6",
            ExpirationMonth = "expirationMonth4",
            ExpirationYear = "expirationYear0",
            Type = "type4",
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
            TotalAmount = "102.21",
            Currency = "USD",
            DiscountAmount = "discountAmount2",
            DutyAmount = "dutyAmount2",
            GratuityAmount = "gratuityAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo2
        {
            Title = "title4",
            FirstName = "firstName4",
            MiddleName = "middleName6",
            LastName = "lastName2",
            Company = new Company
            {
                Name = "name0",
                Address1 = "address18",
                Address2 = "address22",
                Locality = "locality0",
                AdministrativeArea = "administrativeArea6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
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

