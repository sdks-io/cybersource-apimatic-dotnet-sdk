
# Create Subscription Request

*This model accepts additional fields of type object.*

## Structure

`CreateSubscriptionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation3`](../../doc/models/client-reference-information-3.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation65`](../../doc/models/processing-information-65.md) | Optional | - |
| `PlanInformation` | [`PlanInformation8`](../../doc/models/plan-information-8.md) | Optional | - |
| `SubscriptionInformation` | [`SubscriptionInformation`](../../doc/models/subscription-information.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation39`](../../doc/models/payment-information-39.md) | Optional | - |
| `OrderInformation` | [`OrderInformation52`](../../doc/models/order-information-52.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CreateSubscriptionRequest createSubscriptionRequest = new CreateSubscriptionRequest
{
    ClientReferenceInformation = new ClientReferenceInformation3
    {
        Code = "TC501713",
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
        StartDate = "2025-06-11",
        Code = "code8",
        PlanId = "6868912495476705603955",
        OriginalTransactionId = "016153570198200",
        OriginalTransactionAuthorizedAmount = "originalTransactionAuthorizedAmount0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation39
    {
        Customer = new Customer59
        {
            Id = "C24F5921EB870D99E053AF598E0A4105",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

