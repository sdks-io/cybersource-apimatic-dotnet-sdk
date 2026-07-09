
# Transaction Advice Addendum

*This model accepts additional fields of type object.*

## Structure

`TransactionAdviceAddendum`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | `string` | Optional | Four Transaction Advice Addendum (TAA) fields. These fields are used to display descriptive information<br>about a transaction on the customer’s American Express card statement. When you send TAA fields, start<br>with amexdata_taa1, then ...taa2, and so on. Skipping a TAA field causes subsequent TAA fields to be<br>ignored.<br><br>To use these fields, contact CyberSource Customer Support to have your account enabled for this feature.<br><br>**Constraints**: *Maximum Length*: `40` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TransactionAdviceAddendum transactionAdviceAddendum = new TransactionAdviceAddendum
{
    Data = "data8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

