
# Update Subscription

*This model accepts additional fields of type object.*

## Structure

`UpdateSubscription`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation3`](../../doc/models/client-reference-information-3.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation65`](../../doc/models/processing-information-65.md) | Optional | - |
| `PlanInformation` | [`PlanInformation11`](../../doc/models/plan-information-11.md) | Optional | - |
| `SubscriptionInformation` | [`SubscriptionInformation4`](../../doc/models/subscription-information-4.md) | Optional | - |
| `OrderInformation` | [`OrderInformation55`](../../doc/models/order-information-55.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

UpdateSubscription updateSubscription = new UpdateSubscription
{
    ClientReferenceInformation = new ClientReferenceInformation3
    {
        Code = "code4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation65
    {
        CommerceIndicator = "commerceIndicator4",
        AuthorizationOptions = new RbsAuthorizationOptions
        {
            Initiator = new Initiator31
            {
                Type = "type4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PlanInformation = new PlanInformation11
    {
        BillingCycles = new BillingCycles
        {
            Total = "total8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SubscriptionInformation = new SubscriptionInformation4
    {
        Code = "code8",
        PlanId = "planId8",
        Name = "name0",
        StartDate = "startDate0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation55
    {
        AmountDetails = new AmountDetails54
        {
            BillingAmount = "billingAmount4",
            SetupFee = "setupFee0",
            Surcharge = new Surcharge3
            {
                Amount = "amount6",
                Description = "description4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

