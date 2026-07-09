
# Embedded Actions

Contains embedded actions, that includes status and response for every actions in the list.

*This model accepts additional fields of type object.*

## Structure

`EmbeddedActions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Capture` | [`Capture1`](../../doc/models/capture-1.md) | Optional | - |
| `Decision` | [`Decision`](../../doc/models/decision.md) | Optional | - |
| `ConsumerAuthentication` | [`Consumerauthentication`](../../doc/models/consumerauthentication.md) | Optional | - |
| `ValidateConsumerAuthentication` | [`Validateconsumerauthentication`](../../doc/models/validateconsumerauthentication.md) | Optional | - |
| `WatchlistScreening` | [`Watchlistscreening`](../../doc/models/watchlistscreening.md) | Optional | - |
| `TokenCreate` | [`Tokencreate`](../../doc/models/tokencreate.md) | Optional | - |
| `TokenUpdate` | [`Tokenupdate`](../../doc/models/tokenupdate.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EmbeddedActions embeddedActions = new EmbeddedActions
{
    Capture = new Capture1
    {
        Status = "status8",
        Reason = "reason4",
        Message = "message0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Decision = new Decision
    {
        Status = "status4",
        Reason = "reason8",
        Message = "message2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ConsumerAuthentication = new Consumerauthentication
    {
        Status = "status0",
        Reason = "reason4",
        Message = "message8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ValidateConsumerAuthentication = new Validateconsumerauthentication
    {
        Status = "status8",
        Reason = "reason2",
        Message = "message6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    WatchlistScreening = new Watchlistscreening
    {
        Status = "status8",
        Reason = "reason4",
        Message = "message0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

