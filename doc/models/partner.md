
# Partner

*This model accepts additional fields of type object.*

## Structure

`Partner`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OriginalTransactionId` | `string` | Optional | Value that links the previous transaction to the current follow-on request. This value is assigned by the client<br>software that is installed on the POS terminal, which makes it available to the terminal’s software and to<br>CyberSource. Therefore, you can use this value to reconcile transactions between CyberSource and the terminal’s<br>software.<br><br>CyberSource does not forward this value to the processor. Instead, the value is forwarded to the CyberSource<br>reporting functionality.<br><br>This field is supported only on these processors:<br><br>- American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- OmniPay Direct<br>- SIX<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `32` |
| `DeveloperId` | `string` | Optional | Identifier for the developer that helped integrate a partner solution to CyberSource.<br><br>Send this value in all requests that are sent through the partner solutions built by that developer.<br>CyberSource assigns the ID to the developer.<br><br>**Note** When you see a developer ID of 999 in reports, the developer ID that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `SolutionId` | `string` | Optional | Identifier for the partner that is integrated to CyberSource.<br><br>Send this value in all requests that are sent through the partner solution. CyberSource assigns the ID to the partner.<br><br>**Note** When you see a solutionId of 999 in reports, the solutionId that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `ThirdPartyCertificationNumber` | `string` | Optional | Value that identifies the application vendor and application version for a third party gateway.<br>CyberSource provides you with this value during testing and validation.<br>This field is supported only on CyberSource through VisaNet.<br><br>#### Used by<br><br>**Authorization, Authorization Reversal, Capture, Credit, Incremental Authorization, and Void**<br>Optional field.<br><br>#### PIN debit<br><br>Required field for PIN debit credit, PIN debit purchase, or PIN debit reversal request.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Partner partner = new Partner
{
    OriginalTransactionId = "originalTransactionId0",
    DeveloperId = "developerId0",
    SolutionId = "solutionId2",
    ThirdPartyCertificationNumber = "thirdPartyCertificationNumber6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

