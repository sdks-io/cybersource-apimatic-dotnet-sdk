
# Get Subscriptions Payments Response 1

*This model accepts additional fields of type object.*

## Structure

`GetSubscriptionsPaymentsResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links244`](../../doc/models/links-244.md) | Optional | - |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `Status` | `string` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- COMPLETED<br>- PENDING_REVIEW<br>- DECLINED<br>- INVALID_REQUEST |
| `BillingCyclesToSkip` | `List<int>` | Optional | A list of billing cycles that are marked to be skipped. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

GetSubscriptionsPaymentsResponse1 getSubscriptionsPaymentsResponse1 = new GetSubscriptionsPaymentsResponse1
{
    Links = new Links244
    {
        Self = new Self
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Update = new Update
        {
            Href = "href8",
            Method = "method0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SubmitTimeUtc = "submitTimeUtc6",
    Status = "status4",
    BillingCyclesToSkip = new List<int>
    {
        106,
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

