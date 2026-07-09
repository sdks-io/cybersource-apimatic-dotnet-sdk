
# Authorization Information

*This model accepts additional fields of type object.*

## Structure

`AuthorizationInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApprovalCode` | `string` | Optional | The authorization code returned by the processor.<br><br>**Constraints**: *Maximum Length*: `6` |
| `ReasonCode` | `string` | Optional | Reply flag for the original transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `ReversalSubmitted` | `string` | Optional | Flag indicating whether a full authorization reversal was successfully submitted.<br><br>Possible values:<br><br>- Y: The authorization reversal was successfully submitted.<br>- N: The authorization reversal was not successfully submitted. You must send a credit request for a refund.<br><br>This field is supported only for **FDC Nashville Global**.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AuthorizationInformation authorizationInformation = new AuthorizationInformation
{
    ApprovalCode = "approvalCode4",
    ReasonCode = "reasonCode8",
    ReversalSubmitted = "reversalSubmitted8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

