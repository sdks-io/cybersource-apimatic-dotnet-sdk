
# Account Features 3

*This model accepts additional fields of type object.*

## Structure

`AccountFeatures3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BalanceAmount` | `string` | Optional | Remaining balance on the account.<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Remaining balance on the prepaid card.<br><br>Returned by PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `12` |
| `PreviousBalanceAmount` | `string` | Optional | Remaining balance on the account.<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Remaining balance on the prepaid card.<br><br>Returned by PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `12` |
| `Currency` | `string` | Optional | Currency of the remaining balance on the account. For the possible values, see the [ISO Standard Currency Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf)<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Currency of the remaining balance on the prepaid card.<br><br>Returned by PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `5` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AccountFeatures3 accountFeatures3 = new AccountFeatures3
{
    BalanceAmount = "balanceAmount0",
    PreviousBalanceAmount = "previousBalanceAmount2",
    Currency = "currency8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

