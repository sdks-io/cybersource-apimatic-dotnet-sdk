
# Post Tokenized Card Response

*This model accepts additional fields of type object.*

## Structure

`PostTokenizedCardResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links39`](../../doc/models/links-39.md) | Optional, Read-only | - |
| `TokenizedCard` | [`TokenizedCard9`](../../doc/models/tokenized-card-9.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PostTokenizedCardResponse postTokenizedCardResponse = new PostTokenizedCardResponse
{
    Links = new Links39
    {
        Self = new Self38
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard9
    {
        Id = "id0",
        MObject = "object2",
        Source = "source4",
        State = "state4",
        EnrollmentId = "enrollmentId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

