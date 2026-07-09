
# Order Information

*This model accepts additional fields of type object.*

## Structure

`OrderInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExtensionDays` | `string` | Optional | Request field for merchant to increase the AUTH expiry days for Klarna Advantage Plus.<br>Applicable for Re-Authorization (AP_REAUTH) service.<br><br>**Constraints**: *Maximum Length*: `19` |
| `AmountDetails` | [`AmountDetails`](../../doc/models/amount-details.md) | Optional | - |
| `BillTo` | [`BillTo`](../../doc/models/bill-to.md) | Optional | - |
| `ShipTo` | [`ShipTo`](../../doc/models/ship-to.md) | Optional | - |
| `LineItems` | [`List<LineItem>`](../../doc/models/line-item.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails`](../../doc/models/invoice-details.md) | Optional | - |
| `ShippingDetails` | [`ShippingDetails`](../../doc/models/shipping-details.md) | Optional | Contains shipping information not related to address. |
| `DigitalCurrency` | [`DigitalCurrency`](../../doc/models/digital-currency.md) | Optional | Digital currency information for the order. |
| `ReturnsAccepted` | `bool?` | Optional | This is only needed when you are requesting both payment and DM service at same time.<br><br>Boolean that indicates whether returns are accepted for this order.<br>This field can contain one of the following values:<br><br>- true: Returns are accepted for this order.<br>- false: Returns are not accepted for this order. |
| `IsCryptocurrencyPurchase` | `string` | Optional | #### Visa Platform Connect :<br><br>This API will contain the Flag that specifies whether the payment is for the purchase of cryptocurrency.<br>Additional values to add :<br>This API will contain the Flag that specifies whether the payment is for the purchase of cryptocurrency.<br>valid values are<br><br>- Y/y, true<br>- N/n, false |
| `CutoffDateTime` | `string` | Optional | Starting date and time for an event or a journey that is independent of which transportation mechanism, in UTC. The cutoffDateTime will supersede travelInformation.transit.airline.legs[].departureDate and travelInformation.transit.airline.legs[].departureTime if these fields are supplied in the request.<br>Format: YYYY-MM-DDThh:mm:ssZ. Example 2016-08-11T22:47:57Z equals August 11, 2016, at 22:47:57 (10:47:57 p.m.). The T separates the date and the time. The Z indicates UTC. |
| `PreOrder` | `string` | Optional | Indicates whether cardholder is placing an order with a future availability or release date.<br>This field can contain one of these values:<br><br>- MERCHANDISE_AVAILABLE: Merchandise available<br>- FUTURE_AVAILABILITY: Future availability |
| `PreOrderDate` | `string` | Optional | Expected date that a pre-ordered purchase will be available. Format: YYYYMMDD<br><br>**Constraints**: *Maximum Length*: `10` |
| `Reordered` | `bool?` | Optional | Indicates whether the cardholder is reordering previously purchased merchandise.<br>This field can contain one of these values:<br><br>- false: First time ordered<br>- true: Reordered |
| `TotalOffersCount` | `string` | Optional | Total number of articles/items in the order as a numeric decimal count.<br>Possible values: 00 - 99<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation orderInformation = new OrderInformation
{
    ExtensionDays = "extensionDays8",
    AmountDetails = new AmountDetails
    {
        RefundBalance = "refundBalance2",
        GiftWrapAmount = "giftWrapAmount6",
        InvoiceAmount = "invoiceAmount2",
        TotalAmount = "totalAmount4",
        SubTotalAmount = "subTotalAmount0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        MiddleName = "middleName6",
        NameSuffix = "nameSuffix8",
        Title = "title4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo
    {
        Title = "title0",
        FirstName = "firstName0",
        MiddleName = "middleName2",
        LastName = "lastName8",
        Address1 = "address12",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem>
    {
        new LineItem
        {
            ProductCode = "productCode4",
            ProductName = "productName8",
            ProductSku = "productSku8",
            Quantity = 132,
            UnitPrice = "unitPrice8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

