
# Processing Information 21

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionList` | `List<string>` | Optional | Array of actions (one or more) to be included in the order to invoke bundled services along with order.<br>Possible values:<br><br>- `AP_ORDER`: Use this when Alternative Payment Order service is requested. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation21 processingInformation21 = new ProcessingInformation21
{
    ActionList = new List<string>
    {
        "actionList3",
        "actionList4",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

