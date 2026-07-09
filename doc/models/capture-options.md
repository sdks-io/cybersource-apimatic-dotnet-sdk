
# Capture Options

*This model accepts additional fields of type object.*

## Structure

`CaptureOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CaptureSequenceNumber` | `int?` | Optional | Capture number when requesting multiple partial captures for one authorization.<br>Used along with `totalCaptureCount` to track which capture is being processed.<br><br>For example, the second of five captures would be passed to CyberSource as:<br><br>- `captureSequenceNumber_ = 2`, and<br>- `totalCaptureCount = 5`<br><br>**Constraints**: `>= 1`, `<= 99` |
| `TotalCaptureCount` | `int?` | Optional | Total number of captures when requesting multiple partial captures for one payment.<br>Used along with `captureSequenceNumber` field to track which capture is being processed.<br><br>For example, the second of five captures would be passed to CyberSource as:<br><br>- `captureSequenceNumber = 2`, and<br>- `totalCaptureCount = 5`<br><br>**Constraints**: `>= 1`, `<= 99` |
| `DateToCapture` | `string` | Optional | Date on which you want the capture to occur. This field is supported only for CyberSource through VisaNet.<br>Format: `MMDD`<br><br>#### Used by<br><br>**Authorization**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `4` |
| `IsFinal` | `string` | Optional | Indicates whether to release the authorization hold on the remaining funds.  <br>Possible Values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `Notes` | `string` | Optional | An informational note about this settlement. Appears in both the payer's transaction history and the emails that the payer receives.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ReconciliationId` | `string` | Optional | Used for authbill request when capture field equals true<br><br>**Constraints**: *Maximum Length*: `60` |
| `ReconciliationIdAlternate` | `string` | Optional | Used by Nike merchant to send 12 digit order number<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CaptureOptions captureOptions = new CaptureOptions
{
    CaptureSequenceNumber = 99,
    TotalCaptureCount = 60,
    DateToCapture = "dateToCapture0",
    IsFinal = "isFinal2",
    Notes = "notes2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

