
# Links 246

*This model accepts additional fields of type object.*

## Structure

`Links246`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionDetail` | [`TransactionDetail`](../../doc/models/transaction-detail.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Links246 links246 = new Links246
{
    TransactionDetail = new TransactionDetail
    {
        Href = "href0",
        Method = "method8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

