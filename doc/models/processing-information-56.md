
# Processing Information 56

Decides whether to call Payer Authentication or Watchlist Screening service along with DM or not.

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation56`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionList` | `List<string>` | Optional | - Use `CONSUMER_AUTHENTICATION` to use Payer Authentication along with Decision Manager. For any other value, only Decision Manager will run.<br>- Use `WATCHLIST_SCREENING`  when you want to call Watchlist Screening service. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation56 processingInformation56 = new ProcessingInformation56
{
    ActionList = new List<string>
    {
        "actionList3",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

