
# Invoice Details 15

*This model accepts additional fields of type object.*

## Structure

`InvoiceDetails15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CostCenter` | `string` | Optional | Cost centre of the merchant. |
| `ProductDescription` | `string` | Optional | Brief description of item. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceDetails15 invoiceDetails15 = new InvoiceDetails15
{
    CostCenter = "costCenter6",
    ProductDescription = "productDescription4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

