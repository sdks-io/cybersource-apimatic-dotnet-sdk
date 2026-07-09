
# Invoice Details 1

invoice Details

*This model accepts additional fields of type object.*

## Structure

`InvoiceDetails1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BarcodeNumber` | `string` | Optional | Barcode ID scanned from the Payment Application.<br><br>**Constraints**: *Maximum Length*: `100` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceDetails1 invoiceDetails1 = new InvoiceDetails1
{
    BarcodeNumber = "barcodeNumber8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

