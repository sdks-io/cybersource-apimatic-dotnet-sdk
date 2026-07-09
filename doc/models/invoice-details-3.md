
# Invoice Details 3

*This model accepts additional fields of type object.*

## Structure

`InvoiceDetails3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductId` | `string` | Optional | Product identifier code. Also known as the Stock Keeping Unit (SKU) code for the product.<br><br>**Constraints**: *Maximum Length*: `35` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceDetails3 invoiceDetails3 = new InvoiceDetails3
{
    ProductId = "productId8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

