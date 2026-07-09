
# Reactivation Information

*This model accepts additional fields of type object.*

## Structure

`ReactivationInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MissedPaymentsCount` | `string` | Optional | Number of payments that should have occurred while the subscription was in a suspended status.<br><br>**Constraints**: *Maximum Length*: `10` |
| `MissedPaymentsTotalAmount` | `string` | Optional | Total amount that will be charged upon reactivation if `processMissedPayments` is set to `true`.<br><br>**Constraints**: *Maximum Length*: `19` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ReactivationInformation reactivationInformation = new ReactivationInformation
{
    MissedPaymentsCount = "missedPaymentsCount2",
    MissedPaymentsTotalAmount = "missedPaymentsTotalAmount4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

