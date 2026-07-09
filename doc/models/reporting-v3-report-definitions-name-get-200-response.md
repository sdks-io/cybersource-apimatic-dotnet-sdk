
# Reporting V3 Report Definitions Name Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ReportDefinitionsNameGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | - |
| `ReportDefinitionId` | `int?` | Optional | - |
| `ReportDefintionName` | `string` | Optional | - |
| `Attributes` | [`List<Attribute>`](../../doc/models/attribute.md) | Optional | - |
| `SupportedFormats` | `List<string>` | Optional | **Constraints**: *Unique Items Required* |
| `Description` | `string` | Optional | - |
| `DefaultSettings` | [`ReportDefinitionDefaultSettings`](../../doc/models/report-definition-default-settings.md) | Optional | - |
| `SubscriptionType` | `string` | Optional | 'The subscription type for which report definition is required. By default the type will be CUSTOM.'<br>Valid Values:<br><br>- 'CLASSIC'<br>- 'CUSTOM'<br>- 'STANDARD' |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ReportingV3ReportDefinitionsNameGet200Response reportingV3ReportDefinitionsNameGet200Response = new ReportingV3ReportDefinitionsNameGet200Response
{
    Type = "type6",
    ReportDefinitionId = 76,
    ReportDefintionName = "reportDefintionName0",
    Attributes = new List<Attribute>
    {
        new Attribute
        {
            Id = "id4",
            Name = "name4",
            Description = "description4",
            FilterType = "filterType4",
            MDefault = false,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Attribute
        {
            Id = "id4",
            Name = "name4",
            Description = "description4",
            FilterType = "filterType4",
            MDefault = false,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    SupportedFormats = new List<string>
    {
        "supportedFormats8",
        "supportedFormats9",
    },
    SubscriptionType = "CLASSIC",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

