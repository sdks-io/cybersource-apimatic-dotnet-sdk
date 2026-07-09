
# Subscription Information 6

*This model accepts additional fields of type object.*

## Structure

`SubscriptionInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Subscription code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Status` | `string` | Optional | Subscription Status:<br><br>- `CANCELLED` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubscriptionInformation6 subscriptionInformation6 = new SubscriptionInformation6
{
    Code = "code4",
    Status = "status8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

