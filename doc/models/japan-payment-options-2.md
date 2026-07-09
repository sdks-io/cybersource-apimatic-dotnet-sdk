
# Japan Payment Options 2

*This model accepts additional fields of type object.*

## Structure

`JapanPaymentOptions2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Optional | This value is a 2-digit code indicating the payment method.<br>Use Payment Method Code value that applies to the tranasction.<br><br>- 10 (One-time payment)<br>- 21, 22, 23, 24  (Bonus(one-time)payment)<br>- 61 (Installment payment)<br>- 31, 32, 33, 34  (Integrated (Bonus + Installment)payment)<br>- 80 (Revolving payment)<br><br>**Constraints**: *Maximum Length*: `2` |
| `Installments` | `string` | Optional | Number of Installments. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

JapanPaymentOptions2 japanPaymentOptions2 = new JapanPaymentOptions2
{
    PaymentMethod = "paymentMethod2",
    Installments = "installments4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

