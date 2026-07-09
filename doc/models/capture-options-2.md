
# Capture Options 2

*This model accepts additional fields of type object.*

## Structure

`CaptureOptions2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CaptureSequenceNumber` | `int?` | Optional | Capture number when requesting multiple partial captures for one authorization.<br>Used along with `totalCaptureCount` to track which capture is being processed.<br><br>For example, the second of five captures would be passed to CyberSource as:<br><br>- `captureSequenceNumber_ = 2`, and<br>- `totalCaptureCount = 5`<br><br>**Constraints**: `>= 1`, `<= 99` |
| `TotalCaptureCount` | `int?` | Optional | Total number of captures when requesting multiple partial captures for one payment.<br>Used along with `captureSequenceNumber` field to track which capture is being processed.<br><br>For example, the second of five captures would be passed to CyberSource as:<br><br>- `captureSequenceNumber = 2`, and<br>- `totalCaptureCount = 5`<br><br>**Constraints**: `>= 1`, `<= 99` |
| `IsFinal` | `string` | Optional | Indicates whether to release the authorization hold on the remaining funds.  <br>Possible Values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `Notes` | `string` | Optional | An informational note about this settlement. Appears in both the payer's transaction history and the emails that the payer receives.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ReconciliationIdAlternate` | `string` | Optional | Used by Nike merchant to send 12 digit order number<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CaptureOptions2 captureOptions2 = new CaptureOptions2
{
    CaptureSequenceNumber = 99,
    TotalCaptureCount = 99,
    IsFinal = "isFinal8",
    Notes = "notes8",
    ReconciliationIdAlternate = "reconciliationIdAlternate2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

