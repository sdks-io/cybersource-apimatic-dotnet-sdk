
# Bank Account

*This model accepts additional fields of type object.*

## Structure

`BankAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Account type.<br><br>Possible Values:<br><br>- checking : C<br>- general ledger : G This value is supported only on Wells Fargo ACH<br>- savings : S (U.S. dollars only)<br>- corporate checking : X (U.S. dollars only)<br><br>**Constraints**: *Maximum Length*: `18` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BankAccount bankAccount = new BankAccount
{
    Type = "type2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

