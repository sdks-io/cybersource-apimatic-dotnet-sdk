
# Client Reference Information 78

*This model accepts additional fields of type object.*

## Structure

`ClientReferenceInformation78`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Partner` | [`Partner38`](../../doc/models/partner-38.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ClientReferenceInformation78 clientReferenceInformation78 = new ClientReferenceInformation78
{
    Partner = new Partner38
    {
        DeveloperId = "developerId0",
        SolutionId = "solutionId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

