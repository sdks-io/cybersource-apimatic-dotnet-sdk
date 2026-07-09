
# Links 18

*This model accepts additional fields of type object.*

## Structure

`Links18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transactions` | [`List<Transaction>`](../../doc/models/transaction.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Links18 links18 = new Links18
{
    Transactions = new List<Transaction>
    {
        new Transaction
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

