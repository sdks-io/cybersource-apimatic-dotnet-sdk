
# Get All Subscriptions Response

*This model accepts additional fields of type object.*

## Structure

`GetAllSubscriptionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links227`](../../doc/models/links-227.md) | Optional | - |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `TotalCount` | `int?` | Optional | total number of subscriptions created |
| `Subscriptions` | [`List<Subscription>`](../../doc/models/subscription.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

GetAllSubscriptionsResponse getAllSubscriptionsResponse = new GetAllSubscriptionsResponse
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
    SubmitTimeUtc = "submitTimeUtc8",
    TotalCount = 232,
    Subscriptions = new List<Subscription>
    {
        new Subscription
        {
            Links = new Links235
            {
                Self = new Self
                {
                    Href = "href0",
                    Method = "method8",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Cancel = new Cancel
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Suspend = new Suspend
                {
                    Href = "href0",
                    Method = "method2",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Activate = new Activate
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Id = "id6",
            PlanInformation = new PlanInformation9
            {
                Code = "code2",
                Name = "name4",
                BillingPeriod = new BillingPeriod
                {
                    Length = "length6",
                    Unit = "unit2",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                BillingCycles = new BillingCycles5
                {
                    Total = "total8",
                    Current = "current2",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            SubscriptionInformation = new SubscriptionInformation2
            {
                Code = "code8",
                PlanId = "planId8",
                Name = "name0",
                StartDate = "startDate0",
                Status = "status8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ClientReferenceInformation = new ClientReferenceInformation3
            {
                Code = "code4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Subscription
        {
            Links = new Links235
            {
                Self = new Self
                {
                    Href = "href0",
                    Method = "method8",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Cancel = new Cancel
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Suspend = new Suspend
                {
                    Href = "href0",
                    Method = "method2",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Activate = new Activate
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Id = "id6",
            PlanInformation = new PlanInformation9
            {
                Code = "code2",
                Name = "name4",
                BillingPeriod = new BillingPeriod
                {
                    Length = "length6",
                    Unit = "unit2",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                BillingCycles = new BillingCycles5
                {
                    Total = "total8",
                    Current = "current2",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            SubscriptionInformation = new SubscriptionInformation2
            {
                Code = "code8",
                PlanId = "planId8",
                Name = "name0",
                StartDate = "startDate0",
                Status = "status8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ClientReferenceInformation = new ClientReferenceInformation3
            {
                Code = "code4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

