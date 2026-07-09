
# Order Information 61

Contains all of the order-related fields, such as the amount and line item details.

*This model accepts additional fields of type object.*

## Structure

`OrderInformation61`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails61`](../../doc/models/amount-details-61.md) | Optional | Contains all of the amount-related fields. |
| `LineItems` | [`List<LineItem17>`](../../doc/models/line-item-17.md) | Optional | List of the line items from the order.<br><br>**Constraints**: *Maximum Items*: `30` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation61 orderInformation61 = new OrderInformation61
{
    AmountDetails = new AmountDetails61
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        BalanceAmount = "balanceAmount8",
        DiscountAmount = "discountAmount2",
        DiscountPercent = "discountPercent6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem17>
    {
        new LineItem17
        {
            ProductSku = "productSku8",
            ProductName = "productName8",
            Quantity = 132,
            UnitPrice = "unitPrice8",
            DiscountAmount = "discountAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem17
        {
            ProductSku = "productSku8",
            ProductName = "productName8",
            Quantity = 132,
            UnitPrice = "unitPrice8",
            DiscountAmount = "discountAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem17
        {
            ProductSku = "productSku8",
            ProductName = "productName8",
            Quantity = 132,
            UnitPrice = "unitPrice8",
            DiscountAmount = "discountAmount4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

