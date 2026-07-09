
# Shipping Details

Contains shipping information not related to address.

*This model accepts additional fields of type object.*

## Structure

`ShippingDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GiftWrap` | `bool?` | Optional | Boolean that indicates whether the customer requested gift wrapping for this<br>purchase. This field can contain one of the following<br>values:<br><br>- true: The customer requested gift wrapping.<br>- false: The customer did not request gift wrapping. |
| `ShippingMethod` | `string` | Optional | Shipping method for the product. Possible values:<br><br>- `lowcost`: Lowest-cost service<br>- `sameday`: Courier or same-day service<br>- `oneday`: Next-day or overnight service<br>- `twoday`: Two-day service<br>- `threeday`: Three-day service<br>- `pickup`: Store pick-up<br>- `other`: Other shipping method<br>- `none`: No shipping method because product is a service or subscription<br><br>Klarna Advantage Plus additional values:<br><br>- `TO_DOOR`: Delivery to door<br>- `TO_CURB`: Delivery to curb<br>- `TO_MAILBOX`: Delivery to mailbox<br>- `PICKUP_BOX`: Pickup from box<br>- `PICKUP_POINT`: Pickup from point<br>- `PICKUP_STORE`: Pickup from store<br>- `PICKUP_WAREHOUSE`: Pickup from warehouse<br>- `DIGITAL_EMAIL`: Digital delivery via email<br>- `DIGITAL_DOWNLOAD`: Digital download<br>- `DIGITAL_OTHER`: Other digital delivery<br>- `PHYSICAL_OTHER`: Other physical delivery<br><br>**Constraints**: *Maximum Length*: `32` |
| `ShipFromPostalCode` | `string` | Optional | Postal code for the address from which the goods are shipped, which is used to establish nexus. The default is<br>the postal code associated with your CyberSource account.<br><br>The postal code must consist of 5 to 9 digits. When the billing country is the U.S., the 9-digit postal code<br>must follow this format:<br><br>`[5 digits][dash][4 digits]`<br><br>Example 12345-6789<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br><br>`[alpha][numeric][alpha][space] [numeric][alpha][numeric]`<br><br>Example A1B 2C3<br><br>This field is frequently used for Level II and Level III transactions.<br><br>**Constraints**: *Maximum Length*: `10` |
| `ShippingCarrier` | `string` | Optional | Name of the shipping carrier/company handling the delivery.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShippingDetails shippingDetails = new ShippingDetails
{
    GiftWrap = false,
    ShippingMethod = "shippingMethod6",
    ShipFromPostalCode = "shipFromPostalCode8",
    ShippingCarrier = "shippingCarrier0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

