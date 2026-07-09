
# Processing Information 12

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankTransferOptions` | [`BankTransferOptions3`](../../doc/models/bank-transfer-options-3.md) | Optional | - |
| `EnhancedDataEnabled` | `bool?` | Optional | The possible values for the reply field are:<br><br>- `true` : the airline data was included in the request to the processor.<br>- `false` : the airline data was not included in the request to the processor.<br><br>Returned by authorization, capture, or credit services. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation12 processingInformation12 = new ProcessingInformation12
{
    BankTransferOptions = new BankTransferOptions3
    {
        SettlementMethod = "settlementMethod4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    EnhancedDataEnabled = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

