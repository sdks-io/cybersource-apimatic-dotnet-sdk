
# Direct Debit

*This model accepts additional fields of type object.*

## Structure

`DirectDebit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Mandate` | [`Mandate`](../../doc/models/mandate.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DirectDebit directDebit = new DirectDebit
{
    Mandate = new Mandate
    {
        ClearingDate = "clearingDate6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

