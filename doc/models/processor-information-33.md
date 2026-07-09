
# Processor Information 33

*This model accepts additional fields of type object.*

## Structure

`ProcessorInformation33`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SystemTraceAuditNumber` | `string` | Optional | This field is returned by authorization and incremental authorization services.<br>System trace number that must be printed on the customer’s receipt.<br><br>**Constraints**: *Maximum Length*: `6` |
| `TransactionId` | `string` | Optional | Network transaction identifier (TID). This value can be used to identify a specific transaction when you are discussing the transaction with your processor.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessorInformation33 processorInformation33 = new ProcessorInformation33
{
    SystemTraceAuditNumber = "systemTraceAuditNumber2",
    TransactionId = "transactionId4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

