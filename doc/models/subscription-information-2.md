
# Subscription Information 2

*This model accepts additional fields of type object.*

## Structure

`SubscriptionInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Subscription code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `PlanId` | `string` | Optional | Plan Id.<br><br>**Constraints**: *Maximum Length*: `26` |
| `Name` | `string` | Optional | Subscription Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `StartDate` | `string` | Optional | Start date of the Subscription<br><br>Start date will be in UTC. Format: YYYY-MM-DDThh:mm:ssZ<br>The T separates the date and the time. The Z indicates UTC.<br><br>**Example** 2022-08-11T22:47:57Z equals August 11, 2022, at 22:47:57 (10:47:57 p.m.). |
| `Status` | `string` | Optional | Subscription Status:<br><br>- `PENDING`<br>- `ACTIVE`<br>- `FAILED`<br>- `COMPLETED`<br>- `DELINQUENT`<br>- `SUSPENDED`<br>- `CANCELLED` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubscriptionInformation2 subscriptionInformation2 = new SubscriptionInformation2
{
    Code = "code2",
    PlanId = "planId4",
    Name = "name4",
    StartDate = "startDate4",
    Status = "status6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

