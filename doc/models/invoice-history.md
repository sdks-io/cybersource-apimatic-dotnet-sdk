
# Invoice History

*This model accepts additional fields of type object.*

## Structure

`InvoiceHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Event` | `string` | Optional | The event triggered for the invoice.<br><br>Possible values:<br><br>- `UNKNOWN`<br>- `DRAFT`<br>- `CREATE`<br>- `UPDATE`<br>- `SEND`<br>- `RESEND`<br>- `REMINDER`<br>- `PAYMENT`<br>- `CANCEL`<br>- `PENDING`<br>- `REJECTED` |
| `Date` | `DateTime?` | Optional | The date and time when the invoice event was triggered in ISO 8601 format. Format: YYYY-MM-DDThh:mm:ssZ |
| `TransactionDetails` | [`TransactionDetails`](../../doc/models/transaction-details.md) | Optional | These details are only returned when the invoice event is `payment`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

InvoiceHistory invoiceHistory = new InvoiceHistory
{
    MEvent = "event8",
    Date = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    TransactionDetails = new TransactionDetails
    {
        TransactionId = "transactionId4",
        Amount = "amount6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

