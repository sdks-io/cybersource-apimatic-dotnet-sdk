
# Reporting V3 Report Definitions Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ReportDefinitionsGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReportDefinitions` | [`List<ReportDefinition>`](../../doc/models/report-definition.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ReportingV3ReportDefinitionsGet200Response reportingV3ReportDefinitionsGet200Response = new ReportingV3ReportDefinitionsGet200Response
{
    ReportDefinitions = new List<ReportDefinition>
    {
        new ReportDefinition
        {
            Type = "type0",
            ReportDefinitionId = 28,
            ReportDefintionName = "reportDefintionName6",
            SupportedFormats = new List<string>
            {
                "supportedFormats8",
                "supportedFormats7",
                "supportedFormats6",
            },
            Description = "description0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new ReportDefinition
        {
            Type = "type0",
            ReportDefinitionId = 28,
            ReportDefintionName = "reportDefintionName6",
            SupportedFormats = new List<string>
            {
                "supportedFormats8",
                "supportedFormats7",
                "supportedFormats6",
            },
            Description = "description0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

