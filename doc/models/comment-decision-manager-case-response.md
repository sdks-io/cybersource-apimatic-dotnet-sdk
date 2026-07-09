
# Comment Decision Manager Case Response

*This model accepts additional fields of type object.*

## Structure

`CommentDecisionManagerCaseResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | UUID uniquely generated for this comments.<br><br>**Constraints**: *Maximum Length*: `26` |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `Status` | `string` | Optional | Status of the comment creation. Possible values are:<br><br>- `COMPLETED` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CommentDecisionManagerCaseResponse commentDecisionManagerCaseResponse = new CommentDecisionManagerCaseResponse
{
    Id = "id2",
    SubmitTimeUtc = "submitTimeUtc2",
    Status = "status4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

