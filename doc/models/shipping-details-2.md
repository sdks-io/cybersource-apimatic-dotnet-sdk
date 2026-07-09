
# Shipping Details 2

*This model accepts additional fields of type object.*

## Structure

`ShippingDetails2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ShipFromPostalCode` | `string` | Optional | Postal code for the address from which the goods are shipped, which is used to establish nexus. The default is<br>the postal code associated with your CyberSource account.<br><br>The postal code must consist of 5 to 9 digits. When the billing country is the U.S., the 9-digit postal code<br>must follow this format:<br><br>`[5 digits][dash][4 digits]`<br><br>Example 12345-6789<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br><br>`[alpha][numeric][alpha][space] [numeric][alpha][numeric]`<br><br>Example A1B 2C3<br><br>This field is frequently used for Level II and Level III transactions.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShippingDetails2 shippingDetails2 = new ShippingDetails2
{
    ShipFromPostalCode = "shipFromPostalCode0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

