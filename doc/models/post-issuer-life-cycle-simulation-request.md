
# Post Issuer Life Cycle Simulation Request

Represents the Issuer LifeCycle Event Simulation for a Tokenized Card.

*This model accepts additional fields of type object.*

## Structure

`PostIssuerLifeCycleSimulationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `State` | `string` | Optional | The new state of the Tokenized Card.<br>Possible Values:<br><br>- ACTIVE<br>- SUSPENDED<br>- DELETED |
| `Card` | [`Card30`](../../doc/models/card-30.md) | Optional | - |
| `Metadata` | [`TmsIssuerLifeCycleEventSimulationMetadata`](../../doc/models/tms-issuer-life-cycle-event-simulation-metadata.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PostIssuerLifeCycleSimulationRequest postIssuerLifeCycleSimulationRequest = new PostIssuerLifeCycleSimulationRequest
{
    State = "state8",
    Card = new Card30
    {
        Last4 = "last48",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Metadata = new TmsIssuerLifeCycleEventSimulationMetadata
    {
        CardArt = new CardArt
        {
            CombinedAsset = new CombinedAsset6
            {
                Update = "update6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

