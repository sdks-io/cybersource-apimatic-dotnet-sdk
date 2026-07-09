
# Error Information 1

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- AVS_FAILED<br>- CONTACT_PROCESSOR<br>- EXPIRED_CARD<br>- PROCESSOR_DECLINED<br>- INSUFFICIENT_FUND<br>- STOLEN_LOST_CARD<br>- ISSUER_UNAVAILABLE<br>- UNAUTHORIZED_CARD<br>- CVN_NOT_MATCH<br>- EXCEEDS_CREDIT_LIMIT<br>- INVALID_CVN<br>- BLOCKED_BY_CARDHOLDER<br>- BLACKLISTED_CUSTOMER<br>- SUSPENDED_ACCOUNT<br>- PAYMENT_REFUSED<br>- CV_FAILED<br>- INVALID_ACCOUNT<br>- GENERAL_DECLINE<br>- INVALID_MERCHANT_CONFIGURATION<br>- DECISION_PROFILE_REJECT<br>- SCORE_EXCEEDS_THRESHOLD<br>- CONSUMER_AUTHENTICATION_REQUIRED<br>- ALLOWABLE_PIN_RETRIES_EXCEEDED<br>- PROCESSOR_ERROR<br>- DAGGREJECTED<br>- DAGGDENIED<br>- DSYSREJECTED |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `Details` | [`List<Detail>`](../../doc/models/detail.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation1 errorInformation1 = new ErrorInformation1
{
    Reason = "reason2",
    Message = "message6",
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

