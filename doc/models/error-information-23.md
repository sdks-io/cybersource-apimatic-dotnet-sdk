
# Error Information 23

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- `EXPIRED_CARD`<br>- `SCORE_EXCEEDS_THRESHOLD`<br>- `DECISION_PROFILE_REVIEW`<br>- `DECISION_PROFILE_REJECT`<br>- `CONSUMER_AUTHENTICATION_REQUIRED`<br>- `INVALID_MERCHANT_CONFIGURATION`<br>- `CONSUMER_AUTHENTICATION_FAILED`<br>- `DECISION_PROFILE_CHALLENGE`<br>- `CUSTOMER_WATCHLIST_MATCH`<br>- `ADDRESS_COUNTRY_WATCHLIST_MATCH`<br>- `EMAIL_COUNTRY_WATCHLIST_MATCH`<br>- `IP_COUNTRY_WATCHLIST_MATCH` |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `Details` | [`List<Detail>`](../../doc/models/detail.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation23 errorInformation23 = new ErrorInformation23
{
    Reason = "reason8",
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
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

