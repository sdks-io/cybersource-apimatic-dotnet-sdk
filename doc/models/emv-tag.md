
# Emv Tag

*This model accepts additional fields of type object.*

## Structure

`EmvTag`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tag` | `string` | Required | EMV tag, 1-10 hex characters.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10`, *Pattern*: `^[0-9A-Fa-f]{1,10}$` |
| `MValue` | `string` | Required | EMV tag value, 1-64 characters.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` |
| `Source` | `string` | Required | Source of the tag.<br><br>Possible Values:<br><br>- CARD<br>- TERMINAL |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EmvTag emvTag = new EmvTag
{
    Tag = "5A",
    MValue = "4111111111111111",
    Source = "CARD",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

