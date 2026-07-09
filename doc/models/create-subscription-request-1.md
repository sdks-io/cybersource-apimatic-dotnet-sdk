
# Create Subscription Request 1

*This model accepts additional fields of type object.*

## Structure

`CreateSubscriptionRequest1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation3`](../../doc/models/client-reference-information-3.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation65`](../../doc/models/processing-information-65.md) | Optional | - |
| `PlanInformation` | [`PlanInformation8`](../../doc/models/plan-information-8.md) | Optional | - |
| `SubscriptionInformation` | [`SubscriptionInformation`](../../doc/models/subscription-information.md) | Optional | - |
| `OrderInformation` | [`OrderInformation52`](../../doc/models/order-information-52.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CreateSubscriptionRequest1 createSubscriptionRequest1 = new CreateSubscriptionRequest1
{
    ClientReferenceInformation = new ClientReferenceInformation3
    {
        Code = "FollowOn from 7216512479796378604957",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation65
    {
        CommerceIndicator = "recurring",
        AuthorizationOptions = new RbsAuthorizationOptions
        {
            Initiator = new Initiator31
            {
                Type = "merchant",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PlanInformation = new PlanInformation8
    {
        BillingPeriod = new BillingPeriod
        {
            Length = "length6",
            Unit = "unit2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillingCycles = new BillingCycles
        {
            Total = "total8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SubscriptionInformation = new SubscriptionInformation
    {
        Name = "Subscription with PlanId",
        StartDate = "2024-08-01",
        Code = "code8",
        PlanId = "6868912495476705603955",
        OriginalTransactionId = "originalTransactionId0",
        OriginalTransactionAuthorizedAmount = "originalTransactionAuthorizedAmount0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation52
    {
        AmountDetails = new AmountDetails51
        {
            Currency = "currency0",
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

