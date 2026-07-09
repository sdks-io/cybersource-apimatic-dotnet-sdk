
# Export Compliance Information 1

*This model accepts additional fields of type object.*

## Structure

`ExportComplianceInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IpCountryConfidence` | `int?` | Optional | Likelihood that the country associated with the customer’s IP address was identified correctly.<br>Returns a value from 1–100, where 100 indicates the highest likelihood.<br>If the country cannot be determined, the value is –1.<br><br>**Constraints**: `>= -1`, `<= 100` |
| `InfoCodes` | `List<string>` | Optional | Returned when the Denied Parties List check (first two codes) or the export service (all others) would have<br>declined the transaction. This field can contain one or more of these values:<br><br>- `MATCH-DPC`: Denied Parties List match.<br>- `UNV-DPC`: Denied Parties List unavailable.<br>- `MATCH-BCO`: Billing country restricted.<br>- `MATCH-EMCO`: Email country restricted.<br>- `MATCH-HCO`: Host name country restricted.<br>- `MATCH-IPCO`: IP country restricted.<br>- `MATCH-SCO`: Shipping country restricted.<br><br>**Constraints**: *Maximum Length*: `255` |
| `WatchList` | [`ExportComplianceWatchList`](../../doc/models/export-compliance-watch-list.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ExportComplianceInformation1 exportComplianceInformation1 = new ExportComplianceInformation1
{
    IpCountryConfidence = 10,
    InfoCodes = new List<string>
    {
        "infoCodes0",
        "infoCodes1",
        "infoCodes2",
    },
    WatchList = new ExportComplianceWatchList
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
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

