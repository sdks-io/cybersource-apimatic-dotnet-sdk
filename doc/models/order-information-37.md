
# Order Information 37

*This model accepts additional fields of type object.*

## Structure

`OrderInformation37`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails38`](../../doc/models/amount-details-38.md) | Optional | Contains `currency` and `totalAmount` for this order. |
| `PreOrder` | `string` | Optional | Indicates whether cardholder is placing an order with a future availability or release date.<br>This field can contain one of these values:<br><br>- MERCHANDISE_AVAILABLE: Merchandise available<br>- FUTURE_AVAILABILITY: Future availability |
| `PreOrderDate` | `string` | Optional | Expected date that a pre-ordered purchase will be available. Format: YYYYMMDD<br><br>**Constraints**: *Maximum Length*: `10` |
| `Reordered` | `bool?` | Optional | Indicates whether the cardholder is reordering previously purchased merchandise.<br>This field can contain one of these values:<br><br>- false: First time ordered<br>- true: Reordered |
| `ShipTo` | [`ShipTo27`](../../doc/models/ship-to-27.md) | Optional | - |
| `LineItems` | [`List<LineItem12>`](../../doc/models/line-item-12.md) | Optional | This array contains detailed information about individual products in the order. |
| `BillTo` | [`BillTo65`](../../doc/models/bill-to-65.md) | Optional | - |
| `TotalOffersCount` | `string` | Optional | Total number of articles/items in the order as a numeric decimal count.<br>Possible values: 00 - 99<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation37 orderInformation37 = new OrderInformation37
{
    AmountDetails = new AmountDetails38
    {
        Currency = "currency0",
        TotalAmount = "totalAmount4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PreOrder = "preOrder2",
    PreOrderDate = "preOrderDate4",
    Reordered = false,
    ShipTo = new ShipTo27
    {
        Address1 = "address12",
        Address2 = "address26",
        Address3 = "address34",
        AdministrativeArea = "administrativeArea0",
        Country = "country8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

