
# Application

*This model accepts additional fields of type object.*

## Structure

`Application`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | The name of the CyberSource transaction type (such as CC settlement or CC authorization) that the merchant wants to process in a transaction request. More than one transaction type can included in a transaction request. Each transaction type separately returns their own status, reasonCode, rCode, and rFlag messages. |
| `Status` | `string` | Optional | The description for this field is not available. |
| `ReasonCode` | `string` | Optional | 3-digit reason code that indicates why the customer profile payment succeeded or failed. |
| `RCode` | `string` | Optional | Indicates whether the service request was successful.<br>Possible values:<br><br>- `-1`: An error occurred.<br>- `0`: The request was declined.<br>- `1`: The request was successful. |
| `RFlag` | `string` | Optional | One-word description of the result of the application. |
| `ReconciliationId` | `string` | Optional | Reference number that you use to reconcile your CyberSource reports with your processor reports. |
| `RMessage` | `string` | Optional | Message that explains the reply flag for the application. |
| `ReturnCode` | `int?` | Optional | The description for this field is not available. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Application application = new Application
{
    Name = "name4",
    Status = "status6",
    ReasonCode = "reasonCode8",
    RCode = "rCode8",
    RFlag = "rFlag8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

