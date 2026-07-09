
# Purchase Options 2

*This model accepts additional fields of type object.*

## Structure

`PurchaseOptions2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsElectronicBenefitsTransfer` | `bool?` | Optional | Flag that indicates whether this transaction is an EBT transaction. Possible values:<br><br>- `true`<br>- `false`<br><br>#### PIN debit<br><br>Required field for EBT and EBT voucher transactions that use PIN debit credit or PIN debit purchase; otherwise, not used. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PurchaseOptions2 purchaseOptions2 = new PurchaseOptions2
{
    IsElectronicBenefitsTransfer = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

