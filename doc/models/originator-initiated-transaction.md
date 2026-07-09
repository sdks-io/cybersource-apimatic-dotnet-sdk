
# Originator Initiated Transaction

*This model accepts additional fields of type object.*

## Structure

`OriginatorInitiatedTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OriginalTransactionId` | `string` | Optional | Contains a Visa-generated Transaction Identifier (TID) that is unique for each original authorization and financial request. The identifier links original messages to subsequent messages.<br><br>Conditional field. If the `processingInformation.fundingOptions.initiator.type`=`originator`, this field is mandatory.<br><br>**Notes**:<br><br>1. If an Pull Funds Transfer (AFT) transaction has a corresponding Push Funds Transfer (OCT) transaction, originators are strongly recommended to take the Transaction ID from the AFT and populate it into the OCT to link the two transactions together.<br>2. Originators must link the Originator-Initiated Transaction with the original transaction using the Transaction Identifier that was generated for the original cardholder initiated transaction. However, for standing-instruction MITs (i.e., recurring), acquirers can use the Transaction Identifier generated for the previous transaction in the series to link the subsequent transactions.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Reason` | `string` | Optional | Possible values:<br><br>- `1`: Resubmission<br>- `2`: Delayed charge<br>- `3`: Reauthorization for split shipment<br>- `4`: No show<br>- `5`: Account top up<br><br>Conditional: This field is not required for recurring transactions or when `processingInformation.fundingOptions.initiator.credentialStoredOnFile` = `True`. It is required for all other originator-initiated (MIT) transactions.<br><br>**Constraints**: *Pattern*: `^(\s{0,1}\|.{1})$` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OriginatorInitiatedTransaction originatorInitiatedTransaction = new OriginatorInitiatedTransaction
{
    OriginalTransactionId = "originalTransactionId0",
    Reason = "reason4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

