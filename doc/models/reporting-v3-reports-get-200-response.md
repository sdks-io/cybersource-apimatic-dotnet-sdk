
# Reporting V3 Reports Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ReportsGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReportSearchResults` | [`List<ReportSearchResult>`](../../doc/models/report-search-result.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ReportingV3ReportsGet200Response reportingV3ReportsGet200Response = new ReportingV3ReportsGet200Response
{
    ReportSearchResults = new List<ReportSearchResult>
    {
        new ReportSearchResult
        {
            Link = new Link
            {
                ReportDownload = new ReportDownload
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ReportDefinitionId = "reportDefinitionId8",
            ReportName = "reportName0",
            ReportMimeType = "reportMimeType2",
            ReportFrequency = "reportFrequency4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new ReportSearchResult
        {
            Link = new Link
            {
                ReportDownload = new ReportDownload
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ReportDefinitionId = "reportDefinitionId8",
            ReportName = "reportName0",
            ReportMimeType = "reportMimeType2",
            ReportFrequency = "reportFrequency4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new ReportSearchResult
        {
            Link = new Link
            {
                ReportDownload = new ReportDownload
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ReportDefinitionId = "reportDefinitionId8",
            ReportName = "reportName0",
            ReportMimeType = "reportMimeType2",
            ReportFrequency = "reportFrequency4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

