
# Avs 1

*This model accepts additional fields of type object.*

## Structure

`Avs1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CodeRaw` | `string` | Optional | AVS result code sent directly from the processor. Returned only when the processor returns this value.<br>**Important** Do not use this field to evaluate the result of AVS. Use for debugging purposes only.<br><br>Returned by authorization service.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Avs1 avs1 = new Avs1
{
    CodeRaw = "codeRaw8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

