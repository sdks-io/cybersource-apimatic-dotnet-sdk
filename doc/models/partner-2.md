
# Partner 2

*This model accepts additional fields of type object.*

## Structure

`Partner2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeveloperId` | `string` | Optional | Identifier for the developer that helped integrate a partner solution to CyberSource.<br><br>Send this value in all requests that are sent through the partner solutions built by that developer.<br>CyberSource assigns the ID to the developer.<br><br>**Note** When you see a developer ID of 999 in reports, the developer ID that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `SolutionId` | `string` | Optional | Identifier for the partner that is integrated to CyberSource.<br><br>Send this value in all requests that are sent through the partner solution. CyberSource assigns the ID to the partner.<br><br>**Note** When you see a solutionId of 999 in reports, the solutionId that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `ThirdPartyCertificationNumber` | `string` | Optional | Value that identifies the application vendor and application version for a third party gateway.<br>CyberSource provides you with this value during testing and validation.<br>This field is supported only on CyberSource through VisaNet.<br><br>#### Used by<br><br>**Authorization, Authorization Reversal, Capture, Credit, Incremental Authorization, and Void**<br>Optional field.<br><br>#### PIN debit<br><br>Required field for PIN debit credit, PIN debit purchase, or PIN debit reversal request.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Partner2 partner2 = new Partner2
{
    DeveloperId = "developerId0",
    SolutionId = "solutionId8",
    ThirdPartyCertificationNumber = "thirdPartyCertificationNumber6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

