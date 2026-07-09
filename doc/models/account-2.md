
# Account 2

*This model accepts additional fields of type object.*

## Structure

`Account2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CorrectedAccountNumber` | `string` | Optional | Corrected account number from the ACH verification service.<br><br>**Constraints**: *Maximum Length*: `17` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Account2 account2 = new Account2
{
    CorrectedAccountNumber = "correctedAccountNumber6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

