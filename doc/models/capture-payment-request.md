
# Capture Payment Request

*This model accepts additional fields of type object.*

## Structure

`CapturePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation5`](../../doc/models/processing-information-5.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation4`](../../doc/models/payment-information-4.md) | Optional | - |
| `OrderInformation` | [`OrderInformation6`](../../doc/models/order-information-6.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation2`](../../doc/models/buyer-information-2.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation3`](../../doc/models/device-information-3.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation3`](../../doc/models/merchant-information-3.md) | Optional | - |
| `AggregatorInformation` | [`AggregatorInformation1`](../../doc/models/aggregator-information-1.md) | Optional | - |
| `PointOfSaleInformation` | [`PointOfSaleInformation6`](../../doc/models/point-of-sale-information-6.md) | Optional | - |
| `MerchantDefinedInformation` | [`List<MerchantDefinedInformation>`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `MerchantDefinedSecureInformation` | [`MerchantDefinedSecureInformation`](../../doc/models/merchant-defined-secure-information.md) | Optional | The object containing the secure data that the merchant defines. |
| `InstallmentInformation` | [`InstallmentInformation2`](../../doc/models/installment-information-2.md) | Optional | - |
| `TravelInformation` | [`TravelInformation`](../../doc/models/travel-information.md) | Optional | - |
| `PromotionInformation` | [`PromotionInformation`](../../doc/models/promotion-information.md) | Optional | - |
| `ProcessorInformation` | [`ProcessorInformation7`](../../doc/models/processor-information-7.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CapturePaymentRequest capturePaymentRequest = new CapturePaymentRequest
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
    ProcessingInformation = new ProcessingInformation5
    {
        PaymentSolution = "paymentSolution6",
        ReconciliationId = "reconciliationId4",
        LinkId = "linkId8",
        ReportGroup = "reportGroup4",
        VisaCheckoutId = "visaCheckoutId6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation4
    {
        Customer = new Customer
        {
            CustomerId = "customerId4",
            Id = "id0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Card = new Card3
        {
            SourceAccountType = "sourceAccountType0",
            SourceAccountTypeDetails = "sourceAccountTypeDetails0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PaymentType = new PaymentType2
        {
            Method = new Method2
            {
                Name = "name6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation6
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
        LineItems = new List<LineItem3>
        {
            new LineItem3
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

