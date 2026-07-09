
# Create Plan Request

*This model accepts additional fields of type object.*

## Structure

`CreatePlanRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PlanInformation` | [`PlanInformation`](../../doc/models/plan-information.md) | Optional | - |
| `OrderInformation` | [`OrderInformation48`](../../doc/models/order-information-48.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CreatePlanRequest createPlanRequest = new CreatePlanRequest
{
    PlanInformation = new PlanInformation
    {
        Name = "Gold Plan",
        BillingPeriod = new BillingPeriod
        {
            Length = "1",
            Unit = "M",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Code = "code2",
        Description = "New Gold Plan",
        Status = "status6",
        BillingCycles = new BillingCycles
        {
            Total = "12",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation48
    {
        AmountDetails = new AmountDetails47
        {
            Currency = "USD",
            BillingAmount = "10",
            SetupFee = "2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

