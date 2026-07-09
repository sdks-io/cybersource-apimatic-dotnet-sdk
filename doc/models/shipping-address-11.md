
# Shipping Address 11

*This model accepts additional fields of type object.*

## Structure

`ShippingAddress11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Customers Shipping Addresses. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShippingAddress11 shippingAddress11 = new ShippingAddress11
{
    Href = "/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3/shipping-addresses",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

