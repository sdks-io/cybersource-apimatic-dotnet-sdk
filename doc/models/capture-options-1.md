
# Capture Options 1

*This model accepts additional fields of type object.*

## Structure

`CaptureOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FinalCapture` | `string` | Optional | Indicates whether you can make additional captures against the authorized payment.<br>Set to true if you do not intend to capture additional payments against the authorization.<br>Set to false if you intend to capture additional payments<br>Possible Values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CaptureOptions1 captureOptions1 = new CaptureOptions1
{
    FinalCapture = "finalCapture2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

