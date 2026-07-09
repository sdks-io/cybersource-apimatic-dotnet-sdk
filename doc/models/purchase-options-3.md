
# Purchase Options 3

*This model accepts additional fields of type object.*

## Structure

`PurchaseOptions3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BenefitAmount` | `string` | Optional | Workplace benefit amount.<br><br>**Constraints**: *Maximum Length*: `20` |
| `BenefitType` | `string` | Optional | Workplace benefit type.<br>Possible values:<br><br>- 70 = employee benefit<br>- 4T = transportation / transit<br>- 52 = general benefit<br>- 53 = meal voucher<br>- 54 = fuel<br>- 55 = ecological / sustainability<br>- 58 = philanthropy / patronage / consumption<br>- 59 = gift<br>- 5S = sport / culture<br>- 5T = book / education<br><br>**Constraints**: *Maximum Length*: `100` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PurchaseOptions3 purchaseOptions3 = new PurchaseOptions3
{
    BenefitAmount = "benefitAmount6",
    BenefitType = "benefitType6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

