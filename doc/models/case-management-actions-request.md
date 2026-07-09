
# Case Management Actions Request

*This model accepts additional fields of type object.*

## Structure

`CaseManagementActionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DecisionInformation` | [`DecisionInformation`](../../doc/models/decision-information.md) | Required | - |
| `ProcessingInformation` | [`ProcessingInformation60`](../../doc/models/processing-information-60.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CaseManagementActionsRequest caseManagementActionsRequest = new CaseManagementActionsRequest
{
    DecisionInformation = new DecisionInformation
    {
        Decision = "decision2",
        Comments = "comments8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation60
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

