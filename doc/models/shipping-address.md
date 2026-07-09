
# Shipping Address

*This model accepts additional fields of type object.*

## Structure

`ShippingAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique identifier for the Customers Shipping Address token used in the transaction.<br>When you include this value in your request, many of the shipping fields that can be supplied for an authorization or credit<br>become optional.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShippingAddress shippingAddress = new ShippingAddress
{
    Id = "id8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

