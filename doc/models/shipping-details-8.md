
# Shipping Details 8

Contains shipping information not related to address.

*This model accepts additional fields of type object.*

## Structure

`ShippingDetails8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GiftWrap` | `bool?` | Optional | Boolean that indicates whether the customer requested gift wrapping for this<br>purchase. This field can contain one of the following<br>values:<br><br>- true: The customer requested gift wrapping.<br>- false: The customer did not request gift wrapping. |
| `ShippingMethod` | `string` | Optional | Shipping method for the product. Possible values:<br><br>- `lowcost`: Lowest-cost service<br>- `sameday`: Courier or same-day service<br>- `oneday`: Next-day or overnight service<br>- `twoday`: Two-day service<br>- `threeday`: Three-day service<br>- `pickup`: Store pick-up<br>- `other`: Other shipping method<br>- `none`: No shipping method because product is a service or subscription<br><br>Klarna Advantage Plus additional values:<br><br>- `TO_DOOR`: Delivery to door<br>- `TO_CURB`: Delivery to curb<br>- `TO_MAILBOX`: Delivery to mailbox<br>- `PICKUP_BOX`: Pickup from box<br>- `PICKUP_POINT`: Pickup from point<br>- `PICKUP_STORE`: Pickup from store<br>- `PICKUP_WAREHOUSE`: Pickup from warehouse<br>- `DIGITAL_EMAIL`: Digital delivery via email<br>- `DIGITAL_DOWNLOAD`: Digital download<br>- `DIGITAL_OTHER`: Other digital delivery<br>- `PHYSICAL_OTHER`: Other physical delivery<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShippingDetails8 shippingDetails8 = new ShippingDetails8
{
    GiftWrap = false,
    ShippingMethod = "shippingMethod6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

