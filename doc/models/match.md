
# Match

*This model accepts additional fields of type object.*

## Structure

`Match`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Addresses` | `List<string>` | Optional | Address found on the list specified in export_matchN_list<br>for the entity (name and address) in the request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `SanctionList` | `string` | Optional | List on which the first Denied Parties List check match appears.<br>For a list of codes, see "Denied Parties List Check Codes," page 56.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Aliases` | `List<string>` | Optional | Name found on the list specified in export_matchN_list for the entity (name and address) in the request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Programs` | `List<string>` | Optional | Sub-lists matched by the order data. List members are separated by carets (^).<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Match match = new Match
{
    Addresses = new List<string>
    {
        "addresses6",
        "addresses7",
        "addresses8",
    },
    SanctionList = "sanctionList2",
    Aliases = new List<string>
    {
        "aliases2",
    },
    Programs = new List<string>
    {
        "programs1",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

