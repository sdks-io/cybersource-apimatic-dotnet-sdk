
# Reporting V3 Report Subscriptions Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ReportSubscriptionsGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Subscriptions` | [`List<Subscription1>`](../../doc/models/subscription-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ReportingV3ReportSubscriptionsGet200Response reportingV3ReportSubscriptionsGet200Response = new ReportingV3ReportSubscriptionsGet200Response
{
    Subscriptions = new List<Subscription1>
    {
        new Subscription1
        {
            OrganizationId = "organizationId2",
            ReportDefinitionId = "reportDefinitionId4",
            ReportDefinitionName = "reportDefinitionName4",
            ReportMimeType = "reportMimeType8",
            ReportFrequency = "reportFrequency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Subscription1
        {
            OrganizationId = "organizationId2",
            ReportDefinitionId = "reportDefinitionId4",
            ReportDefinitionName = "reportDefinitionName4",
            ReportMimeType = "reportMimeType8",
            ReportFrequency = "reportFrequency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Subscription1
        {
            OrganizationId = "organizationId2",
            ReportDefinitionId = "reportDefinitionId4",
            ReportDefinitionName = "reportDefinitionName4",
            ReportMimeType = "reportMimeType8",
            ReportFrequency = "reportFrequency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

