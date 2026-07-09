
# Invoice Information 4

Contains the updatable invoice information.

*This model accepts additional fields of type object.*

## Structure

`InvoiceInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Description` | `string` | Required | The description included in the invoice.<br><br>**Constraints**: *Maximum Length*: `2000` |
| `DueDate` | `DateTime` | Required | The invoice due date. This field is required for creating an invoice.<br>Format: `YYYY-MM-DD`, where `YYYY` = year, `MM` = month, and `DD` = day |
| `ExpirationDate` | `DateTime?` | Optional | Define an expiration date for the link.<br><br>Format: `YYYY-MM-DD`, where `YYYY` = year, `MM` = month, and `DD` = day |
| `SendImmediately` | `bool?` | Optional | If set to `true`, we send the invoice immediately. If set to `false`, the invoice remains in draft mode.<br><br>**Default**: `false` |
| `AllowPartialPayments` | `bool?` | Optional | If set to `true`, the payer can make a partial invoice payment.<br><br>**Default**: `false` |
| `DeliveryMode` | `string` | Optional | If this field is set to 'None', an invoice will be generated with the status 'CREATED', but no email will be dispatched.<br><br>Possible values:<br><br>- `None`<br>- `Email` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceInformation4 invoiceInformation4 = new InvoiceInformation4
{
    Description = "description4",
    DueDate = DateTime.Parse("2016-03-13"),
    ExpirationDate = DateTime.Parse("2016-03-13"),
    SendImmediately = false,
    AllowPartialPayments = false,
    DeliveryMode = "deliveryMode0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

