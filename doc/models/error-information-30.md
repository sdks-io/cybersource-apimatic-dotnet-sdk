
# Error Information 30

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation30`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- CONTACT_PROCESSOR<br>- INVALID_MERCHANT_CONFIGURATION<br>- STOLEN_LOST_CARD<br>- PROCESSOR_DECLINED<br>- PARTIAL_APPROVAL<br>- PAYMENT_REFUSED<br>- INVALID_ACCOUNT<br>- ISSUER_UNAVAILABLE<br>- INSUFFICIENT_FUND<br>- EXPIRED_CARD<br>- INVALID_PIN<br>- UNAUTHORIZED_CARD<br>- EXCEEDS_CREDIT_LIMIT<br>- DEBIT_CARD_USAGE_LIMIT_EXCEEDED<br>- CVN_NOT_MATCH<br>- DUPLICATE_REQUEST<br>- GENERAL_DECLINE<br>- BLACKLISTED_CUSTOMER<br>- GATEWAY_TIMEOUT<br>- INVALID_DATA<br>- SYSTEM_ERROR<br>- SERVICE_UNAVAILABLE<br>- PROCESSOR_TIMEOUT<br>- PAYMENT_REJECTED<br>- PULL_PAYMENT_REFUSED<br><br>**Constraints**: *Maximum Length*: `31` |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above.<br><br>**Constraints**: *Maximum Length*: `256` |
| `Details` | [`List<Detail102>`](../../doc/models/detail-102.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation30 errorInformation30 = new ErrorInformation30
{
    Reason = "reason6",
    Message = "message0",
    Details = new List<Detail102>
    {
        new Detail102
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Detail102
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Detail102
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

