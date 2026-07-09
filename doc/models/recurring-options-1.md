
# Recurring Options 1

*This model accepts additional fields of type object.*

## Structure

`RecurringOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LoanPayment` | `bool?` | Optional | Flag that indicates whether this is a payment towards an existing contractual loan.<br><br>Possible values:<br><br>- `true`: Loan payment<br>- `false`: (default) Not a loan payment<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecurringOptions1 recurringOptions1 = new RecurringOptions1
{
    LoanPayment = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

