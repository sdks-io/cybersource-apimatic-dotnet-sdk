
# Recurring Payment Information 3

*This model accepts additional fields of type object.*

## Structure

`RecurringPaymentInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountType` | `string` | Optional | Indicates recurring amount type agreed by the cardholder<br>Valid Values :<br>1- Fixed amount recurring payment<br>2- Recurring payment with maximum amount<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RecurringPaymentInformation3 recurringPaymentInformation3 = new RecurringPaymentInformation3
{
    AmountType = "amountType6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

