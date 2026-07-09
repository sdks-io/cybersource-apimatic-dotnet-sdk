
# Processing Information 22

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IntentsId` | `string` | Optional | Set to the value of the requestID field returned in the order service response.<br><br>**Constraints**: *Maximum Length*: `26` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation22 processingInformation22 = new ProcessingInformation22
{
    IntentsId = "intentsId2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

