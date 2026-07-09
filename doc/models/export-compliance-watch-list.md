
# Export Compliance Watch List

*This model accepts additional fields of type object.*

## Structure

`ExportComplianceWatchList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Matches` | [`List<Match>`](../../doc/models/match.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ExportComplianceWatchList exportComplianceWatchList = new ExportComplianceWatchList
{
    Matches = new List<Match>
    {
        new Match
        {
            Addresses = new List<string>
            {
                "addresses8",
            },
            SanctionList = "sanctionList4",
            Aliases = new List<string>
            {
                "aliases0",
                "aliases1",
                "aliases2",
            },
            Programs = new List<string>
            {
                "programs3",
                "programs4",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Match
        {
            Addresses = new List<string>
            {
                "addresses8",
            },
            SanctionList = "sanctionList4",
            Aliases = new List<string>
            {
                "aliases0",
                "aliases1",
                "aliases2",
            },
            Programs = new List<string>
            {
                "programs3",
                "programs4",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

