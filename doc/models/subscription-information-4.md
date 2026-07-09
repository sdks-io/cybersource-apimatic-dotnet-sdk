
# Subscription Information 4

*This model accepts additional fields of type object.*

## Structure

`SubscriptionInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Subscription code is an optional field, If not provided system generates and assign one<br><br>**Constraints**: *Maximum Length*: `10` |
| `PlanId` | `string` | Optional | Plan Id. Use Plan Id from Create Plan Service.<br><br>**Constraints**: *Maximum Length*: `26` |
| `Name` | `string` | Optional | Subscription Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `StartDate` | `string` | Optional | Start date of the Subscription<br><br>Start date must be in UTC. Format: YYYY-MM-DDThh:mm:ssZ<br>The T separates the date and the time. The Z indicates UTC.<br><br>Note: Subscription starts on the day provided in UTC.<br><br>**Example** 2022-08-11T22:47:57Z equals August 11, 2022, at 22:47:57 (10:47:57 p.m.).<br>Subscription will start on August 11,2022. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubscriptionInformation4 subscriptionInformation4 = new SubscriptionInformation4
{
    Code = "code4",
    PlanId = "planId2",
    Name = "name6",
    StartDate = "startDate6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

