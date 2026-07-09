
# Case Management Comments Request

*This model accepts additional fields of type object.*

## Structure

`CaseManagementCommentsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Comments` | `string` | Required | Comments to be added to case.<br><br>**Constraints**: *Maximum Length*: `4000` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CaseManagementCommentsRequest caseManagementCommentsRequest = new CaseManagementCommentsRequest
{
    Comments = "comments2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

