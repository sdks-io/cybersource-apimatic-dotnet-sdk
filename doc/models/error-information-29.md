
# Error Information 29

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation29`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- EXPIRED_CARD<br>- PROCESSOR_DECLINED<br>- STOLEN_LOST_CARD<br>- UNAUTHORIZED_CARD<br>- CVN_NOT_MATCH<br>- INVALID_CVN<br>- BLOCKED_BY_CARDHOLDER<br>- BLACKLISTED_CUSTOMER<br>- INVALID_ACCOUNT<br>- GENERAL_DECLINE<br>- RISK_CONTROL_DECLINE<br>- PROCESSOR_RISK_CONTROL_DECLINE<br>- ALLOWABLE_PIN_RETRIES_EXCEEDED<br>- PROCESSOR_ERROR |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `Details` | [`List<Detail>`](../../doc/models/detail.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation29 errorInformation29 = new ErrorInformation29
{
    Reason = "reason0",
    Message = "message4",
    Details = new List<Detail>
    {
        new Detail
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Detail
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

