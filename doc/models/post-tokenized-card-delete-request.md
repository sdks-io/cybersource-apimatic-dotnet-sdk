
# Post Tokenized Card Delete Request

*This model accepts additional fields of type object.*

## Structure

`PostTokenizedCardDeleteRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | [`Reason`](../../doc/models/reason.md) | Optional | Reason for deleting the network token. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PostTokenizedCardDeleteRequest postTokenizedCardDeleteRequest = new PostTokenizedCardDeleteRequest
{
    Reason = new Reason
    {
        Code = "code2",
        Description = "description4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

