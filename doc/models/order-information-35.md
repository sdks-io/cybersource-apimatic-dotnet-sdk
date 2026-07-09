
# Order Information 35

Contains detailed order-level information.

*This model accepts additional fields of type object.*

## Structure

`OrderInformation35`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails36`](../../doc/models/amount-details-36.md) | Optional | Contains `currency` and `totalAmount` for this order. |
| `PreOrder` | `string` | Optional | Indicates whether cardholder is placing an order with a future availability or release date.<br>This field can contain one of these values:<br><br>- MERCHANDISE_AVAILABLE: Merchandise available<br>- FUTURE_AVAILABILITY: Future availability |
| `PreOrderDate` | `string` | Optional | Expected date that a pre-ordered purchase will be available. Format: YYYYMMDD<br><br>**Constraints**: *Maximum Length*: `10` |
| `CutoffDateTime` | `string` | Optional | Starting date and time for an event or a journey that is independent of which transportation mechanism, in UTC. The cutoffDateTime will supersede travelInformation.departureTime if both are supplied in the request.<br>Format: YYYY-MM-DDThh:mm:ssZ. Example 2016-08-11T22:47:57Z equals August 11, 2016, at 22:47:57 (10:47:57 p.m.). The T separates the date and the time. The Z indicates UTC. |
| `Reordered` | `bool?` | Optional | Indicates whether the cardholder is reordering previously purchased merchandise.<br>This field can contain one of these values:<br><br>- false: First time ordered<br>- true: Reordered |
| `ShippingDetails` | [`ShippingDetails8`](../../doc/models/shipping-details-8.md) | Optional | Contains shipping information not related to address. |
| `ShipTo` | [`ShipTo27`](../../doc/models/ship-to-27.md) | Optional | - |
| `ReturnsAccepted` | `bool?` | Optional | Boolean that indicates whether returns are accepted for this order.<br>This field can contain one of the following values:<br><br>- true: Returns are accepted for this order.<br>- false: Returns are not accepted for this order. |
| `LineItems` | [`List<LineItem11>`](../../doc/models/line-item-11.md) | Optional | This array contains detailed information about individual products in the order. |
| `BillTo` | [`BillTo64`](../../doc/models/bill-to-64.md) | Optional | - |
| `TotalOffersCount` | `string` | Optional | Total number of articles/items in the order as a numeric decimal count.<br>Possible values: 00 - 99<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation35 orderInformation35 = new OrderInformation35
{
    AmountDetails = new AmountDetails36
    {
        Currency = "currency0",
        TotalAmount = "totalAmount4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PreOrder = "preOrder4",
    PreOrderDate = "preOrderDate6",
    CutoffDateTime = "cutoffDateTime2",
    Reordered = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

