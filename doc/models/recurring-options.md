
# Recurring Options

*This model accepts additional fields of type object.*

## Structure

`RecurringOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LoanPayment` | `bool?` | Optional | Flag that indicates whether this is a payment towards an existing contractual loan.<br><br>Possible values:<br><br>- `true`: Loan payment<br>- `false`: (default) Not a loan payment<br><br>**Default**: `false` |
| `FirstRecurringPayment` | `bool?` | Optional | Flag that indicates whether this transaction is the first in a series of recurring payments.<br><br>This field is supported only for **Atos**, **FDC Nashville Global**, and **OmniPay Direct**.<br><br>Possible values:<br><br>- `true` Indicates this is the first payment in a series of recurring payments<br>- `false` (default) Indicates this is not the first payment in a series of recurring payments.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecurringOptions recurringOptions = new RecurringOptions
{
    LoanPayment = false,
    FirstRecurringPayment = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

