
# Invoice Information 1

Contains all of the invoice-specific fields, such as the invoice number and due date.

*This model accepts additional fields of type object.*

## Structure

`InvoiceInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InvoiceNumber` | `string` | Optional | Invoice Number. |
| `Description` | `string` | Optional | The description included in the invoice.<br><br>**Constraints**: *Maximum Length*: `2000` |
| `DueDate` | `DateTime?` | Optional | The invoice due date. This field is required for creating an invoice.<br>Format: `YYYY-MM-DD`, where `YYYY` = year, `MM` = month, and `DD` = day |
| `ExpirationDate` | `DateTime?` | Optional | Define an expiration date for the link.<br><br>Format: `YYYY-MM-DD`, where `YYYY` = year, `MM` = month, and `DD` = day |
| `AllowPartialPayments` | `bool?` | Optional | If set to `true`, the payer can make a partial invoice payment.<br><br>**Default**: `false` |
| `PaymentLink` | `string` | Optional | Returns the payment link to an invoice when the invoice status is `SENT`, `CREATED`, `PARTIAL`, or `PAID`. |
| `DeliveryMode` | `string` | Optional | If this field is set to 'None', an invoice will be generated with the status 'CREATED', but no email will be dispatched.<br><br>Possible values:<br><br>- `None`<br>- `Email` |
| `CustomLabels` | [`List<CustomLabel>`](../../doc/models/custom-label.md) | Optional | A list of custom labels that allows you to override (rename) default field names and control the visibility of specific fields on invoices and items. If the list is empty, the labels will not be overwritten. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceInformation1 invoiceInformation1 = new InvoiceInformation1
{
    InvoiceNumber = "invoiceNumber2",
    Description = "description2",
    DueDate = DateTime.Parse("2016-03-13"),
    ExpirationDate = DateTime.Parse("2016-03-13"),
    AllowPartialPayments = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

