
# Processing Information 23

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SessionType` | `string` | Optional | Will have 2 values, 'U' (Update) , 'N' (New). Any other values will be rejected. Default will be 'N'<br><br>**Constraints**: *Maximum Length*: `5` |
| `PaymentFlowMode` | `string` | Optional | Whether merchant wants to pass the flow Inline or want to invoke Klarna Hosted Page<br><br>**Constraints**: *Maximum Length*: `50` |
| `ActionList` | `List<string>` | Optional | Possible values are one or more of follows:<br><br>- `AP_SESSIONS`: Use this when Alternative Payment Sessions service is requested. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation23 processingInformation23 = new ProcessingInformation23
{
    SessionType = "sessionType8",
    PaymentFlowMode = "paymentFlowMode6",
    ActionList = new List<string>
    {
        "actionList3",
        "actionList4",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

