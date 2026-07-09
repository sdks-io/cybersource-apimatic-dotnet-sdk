
# Partner 16

*This model accepts additional fields of type object.*

## Structure

`Partner16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeveloperId` | `string` | Optional | Identifier for the developer that helped integrate a partner solution to CyberSource.<br><br>Send this value in all requests that are sent through the partner solutions built by that developer.<br>CyberSource assigns the ID to the developer.<br><br>**Note** When you see a developer ID of 999 in reports, the developer ID that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `SolutionId` | `string` | Optional | Identifier for the partner that is integrated to CyberSource.<br><br>Send this value in all requests that are sent through the partner solution. CyberSource assigns the ID to the partner.<br><br>**Note** When you see a solutionId of 999 in reports, the solutionId that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Partner16 partner16 = new Partner16
{
    DeveloperId = "developerId2",
    SolutionId = "solutionId6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

