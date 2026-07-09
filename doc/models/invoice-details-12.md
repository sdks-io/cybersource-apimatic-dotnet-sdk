
# Invoice Details 12

*This model accepts additional fields of type object.*

## Structure

`InvoiceDetails12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductDescription` | `string` | Optional | Brief description of item. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceDetails12 invoiceDetails12 = new InvoiceDetails12
{
    ProductDescription = "productDescription0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

