
# Shipping Details 1

Contains shipping details information for Klarna Advantage Plus Capture transactions.

*This model accepts additional fields of type object.*

## Structure

`ShippingDetails1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ShipFromPostalCode` | `string` | Optional | Postal code for the address from which the goods are shipped, which is used to establish nexus. The default is<br>the postal code associated with your CyberSource account.<br><br>The postal code must consist of 5 to 9 digits. When the billing country is the U.S., the 9-digit postal code<br>must follow this format:<br><br>`[5 digits][dash][4 digits]`<br><br>Example 12345-6789<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br><br>`[alpha][numeric][alpha][space] [numeric][alpha][numeric]`<br><br>Example A1B 2C3<br><br>This field is frequently used for Level II and Level III transactions.<br><br>**Constraints**: *Maximum Length*: `10` |
| `TrackingNumber` | `string` | Optional | Shipment tracking number provided by the merchant.<br>Used to track the shipment of goods to the customer.<br><br>**Constraints**: *Maximum Length*: `100` |
| `TrackingUrl` | `string` | Optional | URL where the customer can track their shipment.<br>Provides real-time tracking information for the delivery.<br><br>**Constraints**: *Maximum Length*: `1024` |
| `ShippingCarrier` | `string` | Optional | Name of the shipping carrier/company handling the delivery.<br><br>**Constraints**: *Maximum Length*: `255` |
| `EstimatedDeliveryDate` | `string` | Optional | Estimated delivery date for the shipment provided by Merchant.<br>Format: YYYYMMDD (e.g., 20251115 for November 15, 2025)<br><br>**Constraints**: *Pattern*: `^[0-9]{8}$` |
| `ShippingMethod` | `string` | Optional | Shipping method for the product. Possible values:<br><br>- `lowcost`: Lowest-cost service<br>- `sameday`: Courier or same-day service<br>- `oneday`: Next-day or overnight service<br>- `twoday`: Two-day service<br>- `threeday`: Three-day service<br>- `pickup`: Store pick-up<br>- `other`: Other shipping method<br>- `none`: No shipping method because product is a service or subscription<br><br>Klarna Advantage Plus additional values:<br><br>- `TO_DOOR`: Delivery to door<br>- `TO_CURB`: Delivery to curb<br>- `TO_MAILBOX`: Delivery to mailbox<br>- `PICKUP_BOX`: Pickup from box<br>- `PICKUP_POINT`: Pickup from point<br>- `PICKUP_STORE`: Pickup from store<br>- `PICKUP_WAREHOUSE`: Pickup from warehouse<br>- `DIGITAL_EMAIL`: Digital delivery via email<br>- `DIGITAL_DOWNLOAD`: Digital download<br>- `DIGITAL_OTHER`: Other digital delivery<br>- `PHYSICAL_OTHER`: Other physical delivery<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShippingDetails1 shippingDetails1 = new ShippingDetails1
{
    ShipFromPostalCode = "shipFromPostalCode8",
    TrackingNumber = "trackingNumber6",
    TrackingUrl = "trackingUrl2",
    ShippingCarrier = "shippingCarrier6",
    EstimatedDeliveryDate = "estimatedDeliveryDate2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

