
# Subscription Information 8

*This model accepts additional fields of type object.*

## Structure

`SubscriptionInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Subscription code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Status` | `string` | Optional | Subscription Status:<br><br>- `ACTIVE` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubscriptionInformation8 subscriptionInformation8 = new SubscriptionInformation8
{
    Code = "code2",
    Status = "status6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

