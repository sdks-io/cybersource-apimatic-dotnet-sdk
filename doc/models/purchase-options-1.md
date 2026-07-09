
# Purchase Options 1

*This model accepts additional fields of type object.*

## Structure

`PurchaseOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EligibilityIndicator` | `string` | Optional | This field contains installment data defined by MasterCard.<br>Possible values:<br><br>- Y = eligible<br>- N = not eligile<br><br>**Constraints**: *Maximum Length*: `20` |
| `Type` | `string` | Optional | Data mapped received in response from MasterCard.<br>Possible values:<br><br>- 01 = Meal Voucher - Employee Nutrition Program<br>- 02 = Food Voucher - Employee Nutrition Program<br>- 03 = Culture Voucher - Worker's Culture Program<br>- 04 = Meal Voucher - Consolidation of Labor Laws<br>- 05 = Food Voucher - Consolidation of Labor Laws<br><br>**Constraints**: *Maximum Length*: `20` |
| `BenefitAmount` | `string` | Optional | Workplace benefit amount.<br><br>**Constraints**: *Maximum Length*: `20` |
| `BenefitType` | `string` | Optional | Workplace benefit type.<br>Possible values:<br><br>- 70 = employee benefit<br>- 4T = transportation / transit<br>- 52 = general benefit<br>- 53 = meal voucher<br>- 54 = fuel<br>- 55 = ecological / sustainability<br>- 58 = philanthropy / patronage / consumption<br>- 59 = gift<br>- 5S = sport / culture<br>- 5T = book / education<br><br>**Constraints**: *Maximum Length*: `100` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PurchaseOptions1 purchaseOptions1 = new PurchaseOptions1
{
    EligibilityIndicator = "eligibilityIndicator8",
    Type = "type0",
    BenefitAmount = "benefitAmount8",
    BenefitType = "benefitType8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

