
# Error Information 31

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation31`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- EXPIRED_CARD<br>- PROCESSOR_DECLINED<br>- STOLEN_LOST_CARD<br>- UNAUTHORIZED_CARD<br>- CVN_NOT_MATCH<br>- INVALID_CVN<br>- BLACKLISTED_CUSTOMER<br>- INVALID_ACCOUNT<br>- GENERAL_DECLINE<br>- RISK_CONTROL_DECLINE<br>- PROCESSOR_RISK_CONTROL_DECLINE<br>- DEBIT_CARD_USAGE_EXCEEDED_LIMIT<br><br>**Constraints**: *Maximum Length*: `31` |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `Details` | [`List<Detail104>`](../../doc/models/detail-104.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation31 errorInformation31 = new ErrorInformation31
{
    Reason = "reason6",
    Message = "message8",
    Details = new List<Detail104>
    {
        new Detail104
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Detail104
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

