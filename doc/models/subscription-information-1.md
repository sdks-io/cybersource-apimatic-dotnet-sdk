
# Subscription Information 1

*This model accepts additional fields of type object.*

## Structure

`SubscriptionInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Subscription code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `Status` | `string` | Optional | Subscription Status:<br><br>- `PENDING`<br>- `ACTIVE`<br>- `FAILED` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubscriptionInformation1 subscriptionInformation1 = new SubscriptionInformation1
{
    Code = "code4",
    Status = "status8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

