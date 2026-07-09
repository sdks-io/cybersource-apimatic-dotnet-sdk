
# Invoice

*This model accepts additional fields of type object.*

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | Invoice Number. |
| `BarcodeNumber` | `string` | Optional | Barcode Number. |
| `ExpirationDate` | `string` | Optional | Expiration Date. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Invoice invoice = new Invoice
{
    Number = "number6",
    BarcodeNumber = "barcodeNumber4",
    ExpirationDate = "expirationDate0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

