
# Order Payment Request

*This model accepts additional fields of type object.*

## Structure

`OrderPaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation3`](../../doc/models/client-reference-information-3.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation21`](../../doc/models/processing-information-21.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation20`](../../doc/models/payment-information-20.md) | Optional | - |
| `OrderInformation` | [`OrderInformation24`](../../doc/models/order-information-24.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderPaymentRequest orderPaymentRequest = new OrderPaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation3
    {
        Code = "code4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation21
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation20
    {
        PaymentType = new PaymentType1
        {
            Method = new Method1
            {
                Name = "name6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        EWallet = new EWallet7
        {
            AccountId = "accountId4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation24
    {
        AmountDetails = new AmountDetails26
        {
            TotalAmount = "totalAmount4",
            Currency = "currency0",
            SubTotalAmount = "subTotalAmount0",
            HandlingAmount = "handlingAmount2",
            ShippingAmount = "shippingAmount6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

