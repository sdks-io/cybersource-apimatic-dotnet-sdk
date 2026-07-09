
# Merchant Initiated Transaction 1

*This model accepts additional fields of type object.*

## Structure

`MerchantInitiatedTransaction1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PreviousTransactionId` | `string` | Optional | Network transaction identifier that was returned in the payment response field _processorInformation.transactionID_<br>in the reply message for either the original merchant-initiated payment in the series or the previous<br>merchant-initiated payment in the series.<br><br>**Constraints**: *Maximum Length*: `15` |
| `OriginalAuthorizedAmount` | `string` | Optional | Amount of the original authorization.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInitiatedTransaction1 merchantInitiatedTransaction1 = new MerchantInitiatedTransaction1
{
    PreviousTransactionId = "previousTransactionId2",
    OriginalAuthorizedAmount = "originalAuthorizedAmount6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

