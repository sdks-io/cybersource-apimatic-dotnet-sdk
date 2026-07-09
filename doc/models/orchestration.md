
# Orchestration

*This model accepts additional fields of type object.*

## Structure

`Orchestration`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InfoCodes` | `List<string>` | Optional | Infocodes indicating which rules were triggered by the Service Orchestration product.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Orchestration orchestration = new Orchestration
{
    InfoCodes = new List<string>
    {
        "infoCodes0",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

