
# Processing Information 27

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionList` | `List<string>` | Optional | Array of actions (one or more) to be included in the payment to invoke bundled services.<br>Possible values are one or more of follows:<br><br>- `TOKEN_RETRIEVE`: Use this when Alternative Payment token retrieval is requested.<br>- `TOKEN_DELETE`: Use this when Alternative Payment token deletion is requested. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation27 processingInformation27 = new ProcessingInformation27
{
    ActionList = new List<string>
    {
        "actionList7",
        "actionList8",
        "actionList9",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

