
# Subscription Information

*This model accepts additional fields of type object.*

## Structure

`SubscriptionInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Subscription code is an optional field, If not provided system generates and assign one<br><br>**Constraints**: *Maximum Length*: `10` |
| `PlanId` | `string` | Optional | Plan Id. Use Plan Id from Create Plan Service.<br><br>**Constraints**: *Maximum Length*: `26` |
| `Name` | `string` | Required | Subscription Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `StartDate` | `string` | Required | Start date of the Subscription<br><br>Start date must be in UTC. Format: YYYY-MM-DDThh:mm:ssZ<br>The T separates the date and the time. The Z indicates UTC.<br><br>Note: Subscription starts on the day provided in UTC.<br><br>**Example** 2022-08-11T22:47:57Z equals August 11, 2022, at 22:47:57 (10:47:57 p.m.).<br>Subscription will start on August 11,2022. |
| `OriginalTransactionId` | `string` | Optional | Network transaction identifier that was returned in the payment response field _processorInformation.transactionId_<br>in the reply message for the original subscription-initializing payment.<br><br>**Constraints**: *Maximum Length*: `50` |
| `OriginalTransactionAuthorizedAmount` | `string` | Optional | Amount of the original subscription-initializing payment.<br><br>*Required when using a Diners or Discover card*.<br><br>**Constraints**: *Maximum Length*: `19` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubscriptionInformation subscriptionInformation = new SubscriptionInformation
{
    Name = "name0",
    StartDate = "startDate0",
    Code = "code8",
    PlanId = "planId8",
    OriginalTransactionId = "originalTransactionId0",
    OriginalTransactionAuthorizedAmount = "originalTransactionAuthorizedAmount0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

