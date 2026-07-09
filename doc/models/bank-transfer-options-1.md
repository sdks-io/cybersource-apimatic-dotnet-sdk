
# Bank Transfer Options 1

*This model accepts additional fields of type object.*

## Structure

`BankTransferOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SettlementMethod` | `string` | Optional | Method used for settlement.<br><br>Possible values:<br><br>- `A`: Automated Clearing House (default for credits and for transactions using Canadian dollars)<br>- `F`: Facsimile draft (U.S. dollars only)<br>- `B`: Best possible (U.S. dollars only) (default if the field has not already been configured for your<br>  merchant ID)<br><br>**Constraints**: *Maximum Length*: `1` |
| `FraudScreeningLevel` | `string` | Optional | Level of fraud screening.<br><br>Possible values:<br><br>- `1`: Validation — default if the field has not already been configured for your merchant ID<br>- `2`: Verification<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BankTransferOptions1 bankTransferOptions1 = new BankTransferOptions1
{
    SettlementMethod = "settlementMethod8",
    FraudScreeningLevel = "fraudScreeningLevel4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

