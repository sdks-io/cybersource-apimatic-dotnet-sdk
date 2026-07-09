
# Japan Payment Options 1

*This model accepts additional fields of type object.*

## Structure

`JapanPaymentOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Optional | This value is a 2-digit code indicating the payment method.<br>Use Payment Method Code value that applies to the tranasction.<br><br>- 10 (One-time payment)<br>- 21, 22, 23, 24  (Bonus(one-time)payment)<br>- 61 (Installment payment)<br>- 31, 32, 33, 34  (Integrated (Bonus + Installment)payment)<br>- 80 (Revolving payment)<br><br>**Constraints**: *Maximum Length*: `2` |
| `Bonuses` | `string` | Optional | Field contains the number of bonuses.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Installments` | `string` | Optional | Number of Installments. |
| `FirstBillingMonth` | `string` | Optional | Billing month in MM format.<br><br>**Constraints**: *Maximum Length*: `2` |
| `BonusAmount` | `string` | Optional | This field contains the bonus amount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `BonusMonth` | `string` | Optional | This field contains the Japan specific first bonus month.<br><br>**Constraints**: *Maximum Length*: `2` |
| `SecondBonusAmount` | `string` | Optional | Field contains the second bonus amount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `SecondBonusMonth` | `string` | Optional | Field contains the Japan specific second bonus month.<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

JapanPaymentOptions1 japanPaymentOptions1 = new JapanPaymentOptions1
{
    PaymentMethod = "paymentMethod8",
    Bonuses = "bonuses0",
    Installments = "installments0",
    FirstBillingMonth = "firstBillingMonth4",
    BonusAmount = "bonusAmount0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

