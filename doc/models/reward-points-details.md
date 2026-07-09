
# Reward Points Details

*This model accepts additional fields of type object.*

## Structure

`RewardPointsDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PointsBeforeRedemption` | `string` | Optional | Loyalty points total balance before redemption.<br>For Example: Points, such as 100<br><br>**Constraints**: *Maximum Length*: `10` |
| `PointsValueBeforeRedemption` | `string` | Optional | The total value of loyalty points before redemption in the default currency. Max characters is 12 excluding the "." symbol<br>For Example: Points, such as 20.00<br><br>**Constraints**: *Maximum Length*: `12` |
| `PointsRedeemed` | `string` | Optional | Number of loyalty points that were redeemed.<br>For Example: Points, such as 100<br><br>**Constraints**: *Maximum Length*: `10` |
| `PointsValueRedeemed` | `string` | Optional | The value of the loyalty points that were redeemed in the default currency. Max characters is 12 excluding the "." symbol<br>For Example: Points, such as 100.00<br><br>**Constraints**: *Maximum Length*: `12` |
| `PointsAfterRedemption` | `string` | Optional | Loyalty Points remaining total balance after redemption.<br>For Example: Points, such as 20.00<br><br>**Constraints**: *Maximum Length*: `10` |
| `PointsValueAfterRedemption` | `string` | Optional | The value of the remaining loyalty points after redumption in the default currency. Max characters is 12 excluding the "." symbol<br>For Example: Points, such as 20.00<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RewardPointsDetails rewardPointsDetails = new RewardPointsDetails
{
    PointsBeforeRedemption = "pointsBeforeRedemption8",
    PointsValueBeforeRedemption = "pointsValueBeforeRedemption0",
    PointsRedeemed = "pointsRedeemed8",
    PointsValueRedeemed = "pointsValueRedeemed8",
    PointsAfterRedemption = "pointsAfterRedemption2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

