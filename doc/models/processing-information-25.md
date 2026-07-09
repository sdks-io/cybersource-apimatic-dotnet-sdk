
# Processing Information 25

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation25`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProcessingInstruction` | `string` | Optional | The instruction to process an order.<br><br>- default value: 'NO_INSTRUCTION'<br>- 'ORDER_SAVED_EXPLICITLY'<br><br>**Constraints**: *Maximum Length*: `36` |
| `AuthorizationOptions` | [`AuthorizationOptions4`](../../doc/models/authorization-options-4.md) | Optional | - |
| `ActionList` | `List<string>` | Optional | Array of actions (one or more) to be included in the order to invoke bundled services along with order.<br>Possible values:<br><br>- `AP_ORDER`: Use this when Alternative Payment Order service is requested. |
| `HighRiskTransactionFlag` | `string` | Optional | Indicates if the transaction is flagged as high risk. |
| `TransactionRetry` | `string` | Optional | Indicates if the transaction is a retry. |
| `LastOneHrTransactionCount` | `string` | Optional | The number of transactions in the last one hour. |
| `LastOneDayTransactionCount` | `string` | Optional | The number of transactions in the last one day. |
| `LastThreeMonthsTxnCount` | `string` | Optional | The number of transactions in the last three months. |
| `TotalTransactionCount` | `string` | Optional | The total number of transactions. |
| `PinVerification` | `string` | Optional | Indicates if PIN verification is required. |
| `FaceIdVerification` | `string` | Optional | Indicates if face ID verification is required. |
| `UserPassedVerification` | `string` | Optional | Indicates if the user passed verification. |
| `IpAddress` | `string` | Optional | The IP address of the user. |
| `TransactionDate` | `string` | Optional | The date of the transaction. |
| `Tangible` | `string` | Optional | Indicates if the transaction involves tangible goods. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation25 processingInformation25 = new ProcessingInformation25
{
    ProcessingInstruction = "processingInstruction4",
    AuthorizationOptions = new AuthorizationOptions4
    {
        AuthType = "authType2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ActionList = new List<string>
    {
        "actionList9",
        "actionList0",
        "actionList1",
    },
    HighRiskTransactionFlag = "highRiskTransactionFlag8",
    TransactionRetry = "transactionRetry4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

