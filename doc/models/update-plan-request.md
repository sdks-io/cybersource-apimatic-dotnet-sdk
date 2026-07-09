
# Update Plan Request

*This model accepts additional fields of type object.*

## Structure

`UpdatePlanRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PlanInformation` | [`PlanInformation4`](../../doc/models/plan-information-4.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation64`](../../doc/models/processing-information-64.md) | Optional | - |
| `OrderInformation` | [`OrderInformation49`](../../doc/models/order-information-49.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

UpdatePlanRequest updatePlanRequest = new UpdatePlanRequest
{
    PlanInformation = new PlanInformation4
    {
        Code = "code2",
        Name = "Gold Plan NA",
        Description = "Updated Gold Plan",
        Status = "status6",
        BillingPeriod = new BillingPeriod
        {
            Length = "2",
            Unit = "W",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillingCycles = new BillingCycles
        {
            Total = "11",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation64
    {
        SubscriptionBillingOptions = new SubscriptionBillingOptions
        {
            ApplyTo = "ALL",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation49
    {
        AmountDetails = new AmountDetails48
        {
            Currency = "USD",
            BillingAmount = "11",
            SetupFee = "2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

