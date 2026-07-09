
# Create Invoice Request

*This model accepts additional fields of type object.*

## Structure

`CreateInvoiceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation78`](../../doc/models/client-reference-information-78.md) | Optional | - |
| `CustomerInformation` | [`CustomerInformation`](../../doc/models/customer-information.md) | Optional | Contains all of the customer-related fields for the invoice. |
| `ProcessingInformation` | [`ProcessingInformation72`](../../doc/models/processing-information-72.md) | Optional | Contains processing information, such as collection details. |
| `InvoiceInformation` | [`InvoiceInformation`](../../doc/models/invoice-information.md) | Required | Contains all of the invoice-specific fields, such as the invoice number and due date. |
| `OrderInformation` | [`OrderInformation60`](../../doc/models/order-information-60.md) | Required | Contains all of the order-related fields, such as the amount and line item details. |
| `MerchantDefinedFieldValues` | [`List<MerchantDefinedFieldValue>`](../../doc/models/merchant-defined-field-value.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CreateInvoiceRequest createInvoiceRequest = new CreateInvoiceRequest
{
    InvoiceInformation = new InvoiceInformation
    {
        Description = "This is a test invoice",
        DueDate = DateTime.Parse("2019-07-11"),
        InvoiceNumber = "98753",
        ExpirationDate = DateTime.Parse("2028-08-11"),
        SendImmediately = true,
        AllowPartialPayments = true,
        DeliveryMode = "email",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation60
    {
        AmountDetails = new AmountDetails60
        {
            TotalAmount = "2623.64",
            Currency = "USD",
            DiscountAmount = "126.08",
            DiscountPercent = "5.0",
            SubAmount = "2749.72",
            MinimumPartialAmount = "20",
            TaxDetails = new TaxDetails13
            {
                Type = "State Tax",
                Amount = "208.04",
                Rate = "8.25",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Freight = new Freight
            {
                Amount = "20.00",
                Taxable = true,
                TaxRate = "10",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem17>
        {
            new LineItem17
            {
                ProductSku = "P653727383",
                ProductName = "First line item's name",
                Quantity = 20,
                UnitPrice = "12.05",
                DiscountAmount = "13.04",
                DiscountPercent = "5.0",
                TaxAmount = "0.0",
                TaxRate = "0.0",
                TotalAmount = "247.86",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ClientReferenceInformation = new ClientReferenceInformation78
    {
        Partner = new Partner38
        {
            DeveloperId = "3435",
            SolutionId = "83745",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CustomerInformation = new CustomerInformation
    {
        Name = "Tanya Lee",
        Email = "tanya.lee@my-email.world",
        MerchantCustomerId = "1234",
        Company = new Company6
        {
            Name = "ABC",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["firstName"] = ApiHelper.JsonDeserialize<object>("\"Tanya\""),
        ["lastName"] = ApiHelper.JsonDeserialize<object>("\"Lee\""),
    },
    ProcessingInformation = new ProcessingInformation72
    {
        RequestPhone = false,
        RequestShipping = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantDefinedFieldValues = new List<MerchantDefinedFieldValue>
    {
        new MerchantDefinedFieldValue
        {
            DefinitionId = 123L,
            MValue = "Some value",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new MerchantDefinedFieldValue
        {
            DefinitionId = 456L,
            MValue = "Another value",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

