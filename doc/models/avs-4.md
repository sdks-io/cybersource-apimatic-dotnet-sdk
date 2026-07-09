
# Avs 4

*This model accepts additional fields of type object.*

## Structure

`Avs4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | AVS result code.<br><br>Code	Description<br><br>- 'Y' Full Match<br>- 'A' Partial Match (street address only)<br>- 'Z' Partial Match (postal/zip only)<br>- 'N' Non-Match<br>- 'U' Unable to Verify<br>- 'R' Indeterminate Outcome (Retry)<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Avs4 avs4 = new Avs4
{
    Code = "code8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

