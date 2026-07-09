
# Combined Asset 6

*This model accepts additional fields of type object.*

## Structure

`CombinedAsset6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Update` | `string` | Optional | Set to "true" to simulate an update to the combined card art asset associated with the Tokenized Card. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CombinedAsset6 combinedAsset6 = new CombinedAsset6
{
    Update = "update6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

