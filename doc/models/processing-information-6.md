
# Processing Information 6

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EnhancedDataEnabled` | `bool?` | Optional | The possible values for the reply field are:<br><br>- `true` : the airline data was included in the request to the processor.<br>- `false` : the airline data was not included in the request to the processor.<br><br>Returned by authorization, capture, or credit services. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation6 processingInformation6 = new ProcessingInformation6
{
    EnhancedDataEnabled = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

