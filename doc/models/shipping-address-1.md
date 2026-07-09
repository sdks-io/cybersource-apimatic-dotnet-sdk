
# Shipping Address 1

*This model accepts additional fields of type object.*

## Structure

`ShippingAddress1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Default` | `bool?` | Optional | Flag that specifies if the Shipping Address should be made the Customers default.<br>Possible values:<br><br>- true<br>- false : (default)<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShippingAddress1 shippingAddress1 = new ShippingAddress1
{
    MDefault = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

