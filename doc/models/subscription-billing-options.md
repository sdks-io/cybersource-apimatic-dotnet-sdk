
# Subscription Billing Options

*This model accepts additional fields of type object.*

## Structure

`SubscriptionBillingOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApplyTo` | `string` | Optional | Valid Values:<br><br>- `ALL` - Change applied to all Subscriptions (Existing + New)<br>- `NEW` - Change applied to New Subsciptions only |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SubscriptionBillingOptions subscriptionBillingOptions = new SubscriptionBillingOptions
{
    ApplyTo = "applyTo6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

