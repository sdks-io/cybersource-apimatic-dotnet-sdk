
# Network

*This model accepts additional fields of type object.*

## Structure

`Network`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EconomicallyRelatedTxnId` | `string` | Optional | Indicates the economically related transaction id<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Network network = new Network
{
    EconomicallyRelatedTxnId = "economicallyRelatedTxnId2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

