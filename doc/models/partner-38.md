
# Partner 38

*This model accepts additional fields of type object.*

## Structure

`Partner38`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeveloperId` | `string` | Optional | Identifier for the developer that integrated a partner solution with Cybersource. Send this value with all requests that are sent through a partner solution built by that developer. Cybersource assigns the ID to the developer.<br><br>**Note** A developerId set to 999 means the submitted developer ID is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `SolutionId` | `string` | Optional | Identifier for the partner that integrated with Cybersource. Send this value with all requests sent through the partner solution. Cybersource assigns the ID to the partner.<br><br>**Note** A solutionId set to 999 means the submitted solutionId is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Partner38 partner38 = new Partner38
{
    DeveloperId = "developerId6",
    SolutionId = "solutionId8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

