
# Order Information 60

Contains all of the order-related fields, such as the amount and line item details.

*This model accepts additional fields of type object.*

## Structure

`OrderInformation60`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails60`](../../doc/models/amount-details-60.md) | Required | Contains all of the amount-related fields. |
| `LineItems` | [`List<LineItem17>`](../../doc/models/line-item-17.md) | Optional | List of the line items from the order.<br><br>**Constraints**: *Maximum Items*: `30` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation60 orderInformation60 = new OrderInformation60
{
    AmountDetails = new AmountDetails60
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        DiscountAmount = "10.00",
        DiscountPercent = "10",
        SubAmount = "subAmount2",
        MinimumPartialAmount = "minimumPartialAmount8",
        TaxDetails = new TaxDetails13
        {
            Type = "type6",
            Amount = "amount6",
            Rate = "rate6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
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
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

