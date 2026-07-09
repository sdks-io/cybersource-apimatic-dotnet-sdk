
# Line Item 13

*This model accepts additional fields of type object.*

## Structure

`LineItem13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UnitPrice` | `string` | Optional | Per-item price of the product. If line items are present in the request, the unit price is a mandatory field.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

LineItem13 lineItem13 = new LineItem13
{
    UnitPrice = "unitPrice4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

