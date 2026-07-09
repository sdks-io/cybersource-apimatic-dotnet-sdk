
# Subscription Information 7

*This model accepts additional fields of type object.*

## Structure

`SubscriptionInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Subscription code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Status` | `string` | Optional | Subscription Status:<br><br>- `SUSPENDED` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubscriptionInformation7 subscriptionInformation7 = new SubscriptionInformation7
{
    Code = "code2",
    Status = "status6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

