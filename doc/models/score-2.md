
# Score 2

*This model accepts additional fields of type object.*

## Structure

`Score2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FactorCodes` | `List<string>` | Optional | Array of factor codes. |
| `Result` | `int?` | Optional | The description for this field is not available. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Score2 score2 = new Score2
{
    FactorCodes = new List<string>
    {
        "factorCodes8",
    },
    Result = 190,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

