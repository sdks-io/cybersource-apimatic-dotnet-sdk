
# Bank 1

*This model accepts additional fields of type object.*

## Structure

`Bank1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`Account2`](../../doc/models/account-2.md) | Optional | - |
| `CorrectedRoutingNumber` | `string` | Optional | Corrected account number from the ACH verification service.<br><br>**Constraints**: *Maximum Length*: `9` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Bank1 bank1 = new Bank1
{
    Account = new Account2
    {
        CorrectedAccountNumber = "correctedAccountNumber4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CorrectedRoutingNumber = "correctedRoutingNumber6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

