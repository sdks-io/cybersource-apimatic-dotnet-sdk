
# Mandate

*This model accepts additional fields of type object.*

## Structure

`Mandate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClearingDate` | `string` | Optional | This is the date on which the SEPA DD should be executed. Debit date: the day on which the payer's account is debited.<br><br>**Constraints**: *Maximum Length*: `8` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Mandate mandate = new Mandate
{
    ClearingDate = "clearingDate6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

