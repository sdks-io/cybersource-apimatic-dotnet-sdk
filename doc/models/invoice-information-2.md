
# Invoice Information 2

*This model accepts additional fields of type object.*

## Structure

`InvoiceInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DueDate` | `DateTime?` | Optional | The invoice due date. This field is required for creating an invoice.<br>Format: `YYYY-MM-DD`, where `YYYY` = year, `MM` = month, and `DD` = day |
| `ExpirationDate` | `DateTime?` | Optional | Define an expiration date for the link.<br><br>Format: `YYYY-MM-DD`, where `YYYY` = year, `MM` = month, and `DD` = day |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceInformation2 invoiceInformation2 = new InvoiceInformation2
{
    DueDate = DateTime.Parse("2016-03-13"),
    ExpirationDate = DateTime.Parse("2016-03-13"),
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

