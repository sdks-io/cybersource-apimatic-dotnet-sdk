
# Partner 33

*This model accepts additional fields of type object.*

## Structure

`Partner33`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SolutionId` | `string` | Optional | Identifier for the partner that is integrated to CyberSource.<br><br>Send this value in all requests that are sent through the partner solution. CyberSource assigns the ID to the partner.<br><br>**Note** When you see a solutionId of 999 in reports, the solutionId that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `ThirdPartyCertificationNumber` | `string` | Optional | Value that identifies the application vendor and application version for a third party gateway.<br>CyberSource provides you with this value during testing and validation.<br>This field is supported only on CyberSource through VisaNet.<br><br>#### Used by<br><br>**Authorization, Authorization Reversal, Capture, Credit, Incremental Authorization, and Void**<br>Optional field.<br><br>#### PIN debit<br><br>Required field for PIN debit credit, PIN debit purchase, or PIN debit reversal request.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Partner33 partner33 = new Partner33
{
    SolutionId = "solutionId6",
    ThirdPartyCertificationNumber = "thirdPartyCertificationNumber0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

