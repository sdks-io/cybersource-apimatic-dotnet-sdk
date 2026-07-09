
# Get All Plans Response

*This model accepts additional fields of type object.*

## Structure

`GetAllPlansResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links227`](../../doc/models/links-227.md) | Optional | - |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `TotalCount` | `int?` | Optional | total number of plans created |
| `Plans` | [`List<Plan>`](../../doc/models/plan.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

GetAllPlansResponse getAllPlansResponse = new GetAllPlansResponse
{
    Links = new Links227
    {
        Self = new Self
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Next = new Next4
        {
            Href = "href4",
            Method = "method4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Previous = new Previous
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SubmitTimeUtc = "submitTimeUtc6",
    TotalCount = 26,
    Plans = new List<Plan>
    {
        new Plan
        {
            Links = new Links1
            {
                Self = new Self
                {
                    Href = "href0",
                    Method = "method8",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Id = "id4",
            PlanInformation = new PlanInformation2
            {
                Code = "code2",
                Status = "status6",
                Name = "name4",
                Description = "description4",
                BillingPeriod = new BillingPeriod
                {
                    Length = "length6",
                    Unit = "unit2",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            OrderInformation = new OrderInformation49
            {
                AmountDetails = new AmountDetails48
                {
                    Currency = "currency0",
                    BillingAmount = "billingAmount4",
                    SetupFee = "setupFee0",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

