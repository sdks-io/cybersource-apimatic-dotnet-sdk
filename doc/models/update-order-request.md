
# Update Order Request

*This model accepts additional fields of type object.*

## Structure

`UpdateOrderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation39`](../../doc/models/client-reference-information-39.md) | Optional | - |
| `OrderInformation` | [`OrderInformation31`](../../doc/models/order-information-31.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation18`](../../doc/models/merchant-information-18.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation28`](../../doc/models/payment-information-28.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation26`](../../doc/models/processing-information-26.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

UpdateOrderRequest updateOrderRequest = new UpdateOrderRequest
{
    ClientReferenceInformation = new ClientReferenceInformation39
    {
        ReconciliationId = "reconciliationId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation31
    {
        AmountDetails = new AmountDetails32
        {
            TotalAmount = "102.21",
            Currency = "USD",
            DiscountAmount = "discountAmount2",
            ShippingAmount = "shippingAmount6",
            ShippingDiscountAmount = "shippingDiscountAmount0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShipTo = new ShipTo11
        {
            FirstName = "RTS",
            LastName = "VDP",
            Address1 = "201 S. Division St.",
            Address2 = "address26",
            Locality = "Ann Arbor",
            AdministrativeArea = "MI",
            PostalCode = "48104-2201",
            Country = "US",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem9>
        {
            new LineItem9
            {
                ProductName = "productName8",
                ProductDescription = "productDescription0",
                ProductSku = "productSku8",
                Quantity = 132,
                TypeOfSupply = "typeOfSupply8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        InvoiceDetails = new InvoiceDetails12
        {
            ProductDescription = "productDescription6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["invoiceDescription"] = ApiHelper.JsonDeserialize<object>("{\"productDescription\":\"Description of the product invoice\"}"),
    },
    MerchantInformation = new MerchantInformation18
    {
        MerchantDescriptor = new MerchantDescriptor11
        {
            Name = "Merchant1",
            Email = "merchant1@gmail.com",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation28
    {
        PaymentType = new PaymentType19
        {
            Name = "ewallet",
            Method = new Method19
            {
                Name = "payPal",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation26
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

