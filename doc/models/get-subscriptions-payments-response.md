
# Get Subscriptions Payments Response

*This model accepts additional fields of type object.*

## Structure

`GetSubscriptionsPaymentsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links243`](../../doc/models/links-243.md) | Optional | - |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `TotalCount` | `int?` | Optional | Total number of payments returned for the subscription, including both past payments and those specified in scheduledPaymentsCount. |
| `CyclesCompletedCount` | [`CyclesCompletedCount`](../../doc/models/cycles-completed-count.md) | Optional | An object containing the count of completed payment cycles by status. |
| `BillingCyclesToSkip` | `List<int>` | Optional | A list of billing cycles that are marked to be skipped. |
| `SubscriptionPayment` | [`List<SubscriptionPayment>`](../../doc/models/subscription-payment.md) | Optional | The list of subscription payment details. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

GetSubscriptionsPaymentsResponse getSubscriptionsPaymentsResponse = new GetSubscriptionsPaymentsResponse
{
    Links = new Links243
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
        Prev = new Prev3
        {
            Href = "href8",
            Method = "method0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SubmitTimeUtc = "submitTimeUtc8",
    TotalCount = 180,
    CyclesCompletedCount = new CyclesCompletedCount
    {
        Paid = 158,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillingCyclesToSkip = new List<int>
    {
        230,
        231,
        232,
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

