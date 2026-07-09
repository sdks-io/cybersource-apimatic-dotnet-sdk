
# Bank Transfer Options 3

*This model accepts additional fields of type object.*

## Structure

`BankTransferOptions3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SettlementMethod` | `string` | Optional | Method used for settlement.<br><br>Possible values:<br><br>- `A`: Automated Clearing House (default for credits and for transactions using Canadian dollars)<br>- `F`: Facsimile draft (U.S. dollars only)<br>- `B`: Best possible (U.S. dollars only) (default if the field has not already been configured for your<br>  merchant ID)<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BankTransferOptions3 bankTransferOptions3 = new BankTransferOptions3
{
    SettlementMethod = "settlementMethod8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

