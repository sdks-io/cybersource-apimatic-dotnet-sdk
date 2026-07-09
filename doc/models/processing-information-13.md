
# Processing Information 13

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionList` | `List<string>` | Optional | Array of actions (one or more) to be included in the void to invoke bundled services along with void.<br>Possible values:<br><br>- `AP_CANCEL`: Use this when Alternative Payment Void service is requested. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation13 processingInformation13 = new ProcessingInformation13
{
    ActionList = new List<string>
    {
        "actionList9",
        "actionList0",
        "actionList1",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

