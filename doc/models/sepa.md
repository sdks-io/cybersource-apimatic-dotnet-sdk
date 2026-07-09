
# Sepa

*This model accepts additional fields of type object.*

## Structure

`Sepa`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DirectDebit` | [`DirectDebit1`](../../doc/models/direct-debit-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Sepa sepa = new Sepa
{
    DirectDebit = new DirectDebit1
    {
        Reference = "reference4",
        SignatureDate = "signatureDate4",
        Url = "url4",
        Type = "type0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

