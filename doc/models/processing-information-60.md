
# Processing Information 60

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation60`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionList` | `List<string>` | Optional | Follow-on action to apply to the case after the decision is successfully applied. Possible values are one of the following:<br><br>- `CAPTURE`<br>- `REVERSE`<br><br>If decision is ACCEPT, then CAPTURE can be used in actionList.<br>If decision is REJECT, then REVERSE can be used. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation60 processingInformation60 = new ProcessingInformation60
{
    ActionList = new List<string>
    {
        "CAPTURE",
        "REVERSE",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

