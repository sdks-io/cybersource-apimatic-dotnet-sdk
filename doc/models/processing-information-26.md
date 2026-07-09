
# Processing Information 26

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionList` | `List<string>` | Optional | Array of actions (one or more) to be included in the void to invoke bundled services along with void.<br>Possible values:<br><br>- `AP_UPDATE_ORDER`: Use this when Alternative Payment Update order service is requested.<br>- `AP_EXTEND_ORDER`: Use this when Alternative Payment extend order service is requested. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation26 processingInformation26 = new ProcessingInformation26
{
    ActionList = new List<string>
    {
        "actionList5",
        "actionList6",
        "actionList7",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

