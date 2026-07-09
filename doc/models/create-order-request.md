
# Create Order Request

*This model accepts additional fields of type object.*

## Structure

`CreateOrderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation39`](../../doc/models/client-reference-information-39.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation25`](../../doc/models/processing-information-25.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation17`](../../doc/models/merchant-information-17.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation26`](../../doc/models/payment-information-26.md) | Optional | - |
| `OrderInformation` | [`OrderInformation30`](../../doc/models/order-information-30.md) | Optional | - |
| `SenderInformation` | [`SenderInformation2`](../../doc/models/sender-information-2.md) | Optional | - |
| `EventInformation` | [`EventInformation`](../../doc/models/event-information.md) | Optional | - |
| `TravelInformation` | [`TravelInformation8`](../../doc/models/travel-information-8.md) | Optional | - |
| `RecipientInformation` | [`RecipientInformation2`](../../doc/models/recipient-information-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CreateOrderRequest createOrderRequest = new CreateOrderRequest
{
    ClientReferenceInformation = new ClientReferenceInformation39
    {
        ReconciliationId = "reconciliationId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation25
    {
        ProcessingInstruction = "processingInstruction8",
        AuthorizationOptions = new AuthorizationOptions4
        {
            AuthType = "authType2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        HighRiskTransactionFlag = "highRiskTransactionFlag2",
        TransactionRetry = "transactionRetry8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantInformation = new MerchantInformation17
    {
        MerchantDescriptor = new MerchantDescriptor11
        {
            Name = "name2",
            Email = "email4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        CancelUrl = "cancelUrl8",
        SuccessUrl = "successUrl6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation26
    {
        PaymentType = new PaymentType19
        {
            Name = "name6",
            Method = new Method19
            {
                Name = "name6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedPaymentMethod = new TokenizedPaymentMethod2
        {
            Description = "description0",
            UsagePattern = "usagePattern8",
            UsageType = "usageType0",
            AllowMultipleTokens = "allowMultipleTokens4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        IndustryType = "industryType6",
        EWallet = new EWallet13
        {
            AccountId = "accountId4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation30
    {
        AmountDetails = new AmountDetails32
        {
            TotalAmount = "totalAmount4",
            Currency = "currency0",
            DiscountAmount = "discountAmount2",
            ShippingAmount = "shippingAmount6",
            ShippingDiscountAmount = "shippingDiscountAmount0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo14
        {
            Email = "email8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShipTo = new ShipTo11
        {
            FirstName = "firstName0",
            LastName = "lastName8",
            Address1 = "address12",
            Address2 = "address26",
            Locality = "locality4",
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
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

