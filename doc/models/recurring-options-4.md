
# Recurring Options 4

*This model accepts additional fields of type object.*

## Structure

`RecurringOptions4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstRecurringPayment` | `bool?` | Optional | Indicates the transaction that is the first of a series of recurring payments.<br><br>- `True` = is first recurring payment<br>- `False` = is not first recurring payment<br><br>Conditional for MITCOF transactions |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecurringOptions4 recurringOptions4 = new RecurringOptions4
{
    FirstRecurringPayment = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

